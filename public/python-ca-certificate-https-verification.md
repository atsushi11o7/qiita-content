---
title: Python で CA を作って証明書を発行し、HTTPS で検証してみた
tags:
  - Python
  - 証明書
  - HTTPS
  - 公開鍵暗号
  - cryptography
private: false
updated_at: '2026-12-20T16:50:09+09:00'
id: 0e517816158dcb2a107b
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

前々回は公開鍵と秘密鍵で署名と暗号化を、前回は JWT と JWKS で公開鍵を配る方法を試しました。

https://qiita.com/atsushi11o7/items/58be67f96e552a7c2d40

https://qiita.com/atsushi11o7/items/fdd47629e5903809c8bf

前回の最後に、JWKS の公開鍵を信頼できるのは、HTTPS で通信相手が本物だと確かめられているからだと書きました。その HTTPS で使われているのが、証明書と CA です。

以前、Let's Encrypt で証明書を取得して Rails API を HTTPS 化する記事を書きましたが、そのときは手順どおりに証明書を取得しただけで、証明書の中身や検証の仕組みは分かっていませんでした。

https://qiita.com/atsushi11o7/items/7eb27130723ef3fb0765

そこで今回は、Python で自分の CA を作ってサーバー証明書を発行し、HTTPS の接続でどう検証されるかを試しました。

内容は次のとおりです。

1. 証明書と CA の仕組み
2. CA を作って証明書を発行する
3. HTTPS サーバーで使う

### 環境

- Python 3.12
- cryptography 51.0.1
- FastAPI 0.165.1
- uvicorn 0.55.0
- requests 2.34.2

## 証明書と CA の仕組み

### 証明書

証明書は、サーバーの公開鍵に「この公開鍵は localhost のものです」という情報を付けて、CA が署名したものです。主に次の情報が入っています。

| 項目 | 中身 |
|---|---|
| Subject | 証明書の持ち主の名前 |
| 公開鍵 | 持ち主の公開鍵 |
| Issuer | 証明書を発行した CA の名前 |
| 有効期間 | この期間の外では使えない |
| ホスト名 | この証明書を使ってよいホスト名（Subject Alternative Name） |
| 署名 | 上の情報に対する、CA の秘密鍵による署名 |

### CA

CA（Certificate Authority、認証局）は、証明書を発行する機関です。Let's Encrypt も CA の一つです。

CA には、信頼の起点となるルート CA と、その下で証明書を発行する中間 CA があります。ルート CA の証明書は、一般的に自分自身の秘密鍵で署名されています。これを自己署名証明書と呼びます。ブラウザや OS には、信頼するルート CA の証明書があらかじめ登録されています。

実際には中間 CA を経由してサーバー証明書を発行するのが一般的ですが、今回は中間 CA を省略して、ルート CA から直接サーバー証明書を発行します。

### 検証の流れ

HTTPS で接続すると、サーバーは自分の証明書をクライアントに送ります。クライアントは主に次のことを確かめます。

- 信頼しているルート CA まで、証明書の署名をたどって検証できるか
- 接続先が、証明書に書かれたホスト名と一致しているか
- 証明書が有効期間内で、用途や制約に問題がないか

このうち、今回のデモで実際に確かめるのは信頼チェーンとホスト名の検証です。有効期間や用途の検証も仕組みは同じですが、今回は実演を省略します。

ただし、証明書は公開されている情報なので、誰でもコピーできます。そのため TLS のハンドシェイクでは、サーバーが証明書の公開鍵に対応する秘密鍵で署名し、自分が証明書の持ち主であることも示します。ここでは、前々回の記事で試した署名と検証が使われています。

前回の JWKS では URL から公開鍵を取ってきましたが、証明書では CA の署名によって公開鍵を信頼します。

## CA を作って証明書を発行する

次の4つを作ります。

1. 本物の CA（名前は `My Test CA`）
2. 本物の CA が発行した、localhost のサーバー証明書
3. 同じ `My Test CA` という名前を名乗る偽の CA
4. 偽の CA が発行した、localhost のサーバー証明書

最後に、2つのサーバー証明書を本物の CA の公開鍵で検証します。

```python
"""
CA を作り、その CA でサーバー証明書を発行する。
比較のために、同じ名前を名乗る偽の CA と、その偽の CA が発行したサーバー証明書も作る。

作るファイル (certs/ の下)
- ca.crt                       : 本物の CA の証明書 (クライアントはこれを信頼する)
- server.key / server.crt      : 本物の CA が発行したサーバー証明書と、その秘密鍵
- fake_server.key / fake_server.crt : 偽の CA が発行したサーバー証明書と、その秘密鍵
"""
from datetime import datetime, timedelta, timezone
from pathlib import Path

from cryptography import x509
from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import rsa
from cryptography.x509.oid import ExtendedKeyUsageOID, NameOID

CERT_DIR = Path(__file__).parent / "certs"
CERT_DIR.mkdir(exist_ok=True)
now = datetime.now(timezone.utc)


def new_key() -> rsa.RSAPrivateKey:
    return rsa.generate_private_key(public_exponent=65537, key_size=2048)


def make_ca(key: rsa.RSAPrivateKey, name: str) -> x509.Certificate:
    subject = x509.Name([x509.NameAttribute(NameOID.COMMON_NAME, name)])
    return (
        x509.CertificateBuilder()
        .subject_name(subject)
        .issuer_name(subject)  # CA の証明書は自分自身で署名する (自己署名)
        .public_key(key.public_key())
        .serial_number(x509.random_serial_number())
        .not_valid_before(now)
        .not_valid_after(now + timedelta(days=365))
        .add_extension(x509.BasicConstraints(ca=True, path_length=0), critical=True)  # CA であることを示す
        .add_extension(x509.KeyUsage(
            digital_signature=True, key_cert_sign=True, crl_sign=True, content_commitment=False,
            key_encipherment=False, data_encipherment=False, key_agreement=False,
            encipher_only=False, decipher_only=False,
        ), critical=True)  # 証明書への署名に使う鍵であることを示す
        .add_extension(x509.SubjectKeyIdentifier.from_public_key(key.public_key()), critical=False)  # 鍵の ID
        .sign(key, hashes.SHA256())
    )


def make_server_cert(server_key: rsa.RSAPrivateKey, ca_cert: x509.Certificate, ca_key: rsa.RSAPrivateKey) -> x509.Certificate:
    return (
        x509.CertificateBuilder()
        .subject_name(x509.Name([x509.NameAttribute(NameOID.COMMON_NAME, "localhost")]))
        .issuer_name(ca_cert.subject)  # 発行者として CA の名前を書く
        .public_key(server_key.public_key())  # サーバーの公開鍵を入れる
        .serial_number(x509.random_serial_number())
        .not_valid_before(now)
        .not_valid_after(now + timedelta(days=90))
        .add_extension(x509.SubjectAlternativeName([x509.DNSName("localhost")]), critical=False)  # 有効なホスト名
        .add_extension(x509.BasicConstraints(ca=False, path_length=None), critical=True)
        .add_extension(x509.ExtendedKeyUsage([ExtendedKeyUsageOID.SERVER_AUTH]), critical=False)  # サーバー用
        .add_extension(x509.AuthorityKeyIdentifier.from_issuer_public_key(ca_key.public_key()), critical=False)  # 発行した CA の鍵の ID
        .sign(ca_key, hashes.SHA256())  # CA の秘密鍵で署名する
    )


def save_key(path: Path, key: rsa.RSAPrivateKey) -> None:
    path.write_bytes(key.private_bytes(
        serialization.Encoding.PEM, serialization.PrivateFormat.PKCS8, serialization.NoEncryption()
    ))


def save_cert(path: Path, cert: x509.Certificate) -> None:
    path.write_bytes(cert.public_bytes(serialization.Encoding.PEM))


# 本物の CA と、その CA が発行したサーバー証明書
ca_key = new_key()
ca_cert = make_ca(ca_key, "My Test CA")
server_key = new_key()
server_cert = make_server_cert(server_key, ca_cert, ca_key)

# 同じ "My Test CA" という名前を名乗る偽の CA と、その CA が発行したサーバー証明書
fake_ca_key = new_key()
fake_ca_cert = make_ca(fake_ca_key, "My Test CA")
fake_server_key = new_key()
fake_server_cert = make_server_cert(fake_server_key, fake_ca_cert, fake_ca_key)

save_cert(CERT_DIR / "ca.crt", ca_cert)
save_key(CERT_DIR / "server.key", server_key)
save_cert(CERT_DIR / "server.crt", server_cert)
save_key(CERT_DIR / "fake_server.key", fake_server_key)
save_cert(CERT_DIR / "fake_server.crt", fake_server_cert)

# 2つのサーバー証明書の中身と、本物の CA で検証した結果を表示する
for label, cert in [("本物の CA が発行", server_cert), ("偽の CA が発行", fake_server_cert)]:
    print(f"===== {label} =====")
    print(f"Subject : {cert.subject.rfc4514_string()}")
    print(f"Issuer  : {cert.issuer.rfc4514_string()}")
    print(f"有効期間: {cert.not_valid_before_utc:%Y-%m-%d} 〜 {cert.not_valid_after_utc:%Y-%m-%d} (UTC)")
    print(f"ホスト名: {cert.extensions.get_extension_for_class(x509.SubjectAlternativeName).value.get_values_for_type(x509.DNSName)}")
    try:
        # 発行者の名前が CA と一致し、CA の公開鍵で署名を検証できるかを確かめる
        cert.verify_directly_issued_by(ca_cert)
        print("本物の CA の公開鍵で検証 → 成功")
    except InvalidSignature:
        print("本物の CA の公開鍵で検証 → 失敗 (InvalidSignature)")
    print()
```

```text
===== 本物の CA が発行 =====
Subject : CN=localhost
Issuer  : CN=My Test CA
有効期間: 2026-12-19 〜 2027-03-19 (UTC)
ホスト名: ['localhost']
本物の CA の公開鍵で検証 → 成功

===== 偽の CA が発行 =====
Subject : CN=localhost
Issuer  : CN=My Test CA
有効期間: 2026-12-19 〜 2027-03-19 (UTC)
ホスト名: ['localhost']
本物の CA の公開鍵で検証 → 失敗 (InvalidSignature)
```

- 2つのサーバー証明書は、Subject も Issuer も同じで、見た目では区別できません
- 本物の CA の公開鍵で検証すると、偽の CA が発行したほうは失敗します

Issuer はただの名前なので、誰でも同じ名前を名乗れます。発行元を確かめるには、名前ではなく署名を検証する必要があります。

なお、`verify_directly_issued_by()` は発行者の名前と署名を確かめるメソッドで、有効期間やホスト名は検証しません。これらも含めた検証は、次の HTTPS の接続で確かめます。

証明書には、BasicConstraints（CA かどうか）、KeyUsage（鍵の用途）、SubjectKeyIdentifier と AuthorityKeyIdentifier（鍵の識別子）などの拡張も入れています。例えば BasicConstraints の `ca=False` は、このサーバー証明書の鍵を使って別の証明書に署名できないようにするためのものです。

:::note warn
この記事では秘密鍵を暗号化せずにファイルに保存しています。実際に使うときは、秘密鍵を適切に管理してください。
:::

## HTTPS サーバーで使う

作った証明書で HTTPS サーバーを立てて、接続してみます。

### サーバー

```python
"""
HTTPS で動かす簡単な API サーバー。

起動 (本物の CA が発行した証明書):
  uvicorn app:app --port 8443 --ssl-keyfile certs/server.key --ssl-certfile certs/server.crt
起動 (偽の CA が発行した証明書):
  uvicorn app:app --port 8444 --ssl-keyfile certs/fake_server.key --ssl-certfile certs/fake_server.crt
"""
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def hello():
    return {"message": "HTTPS で接続できました"}
```

uvicorn の `--ssl-keyfile` と `--ssl-certfile` に、サーバーの秘密鍵と証明書を渡すと HTTPS になります。本物の証明書のサーバーを 8443 番、偽の証明書のサーバーを 8444 番で起動します。

### 接続する側

```python
"""
HTTPS サーバーに接続して、証明書の検証がどうなるかを確かめる。

1. 本物の CA が発行した証明書 + 自分の CA を信頼する
2. 本物の CA が発行した証明書 + 標準の CA だけを信頼する (自分の CA は信頼しない)
3. 偽の CA が発行した証明書   + 自分の CA を信頼する
4. 本物の CA が発行した証明書 + 自分の CA を信頼する + 証明書にない接続先 (127.0.0.1) で接続する
"""
import re

import requests

CA = "certs/ca.crt"

cases = [
    ("1. 本物の証明書、自分の CA を信頼", "https://localhost:8443/", CA),
    ("2. 本物の証明書、標準の CA だけを信頼", "https://localhost:8443/", True),
    ("3. 偽の CA の証明書、自分の CA を信頼", "https://localhost:8444/", CA),
    ("4. 本物の証明書、接続先が証明書と違う", "https://127.0.0.1:8443/", CA),
]

for label, url, verify in cases:
    try:
        # verify に CA の証明書を渡すと、その CA が発行した証明書だけを信頼する
        # True のときは、requests に入っている標準の CA の一覧を使う
        res = requests.get(url, verify=verify)
        print(f"{label:<28} → 成功 {res.json()}")
    except requests.exceptions.SSLError as e:
        reason = re.search(r"certificate verify failed: ([^(]+?)\s*\(", str(e))
        print(f"{label:<28} → 失敗 ({reason.group(1) if reason else e})")
```

### 実行してみる

```bash
# 証明書と秘密鍵を作る（まだ作っていない場合）
python make_certs.py

# ターミナル1
uvicorn app:app --port 8443 --ssl-keyfile certs/server.key --ssl-certfile certs/server.crt

# ターミナル2
uvicorn app:app --port 8444 --ssl-keyfile certs/fake_server.key --ssl-certfile certs/fake_server.crt

# ターミナル3
python client.py
```

```text
1. 本物の証明書、自分の CA を信頼         → 成功 {'message': 'HTTPS で接続できました'}
2. 本物の証明書、標準の CA だけを信頼       → 失敗 (unable to get local issuer certificate)
3. 偽の CA の証明書、自分の CA を信頼     → 失敗 (unable to get local issuer certificate)
4. 本物の証明書、接続先が証明書と違う         → 失敗 (IP address mismatch, certificate is not valid for '127.0.0.1'.)
```

- 1 は、自分の CA を信頼しているので接続できました
- 2 は、`requests` が同梱している標準の CA 一覧に自分の CA が入っていないので、発行元を確かめられず失敗しました
- 3 は、名前は同じでも、偽の CA は信頼している CA ではないので失敗しました
- 4 は、証明書に書かれているのが `localhost` だけなので、IP アドレスの `127.0.0.1` で接続すると失敗しました

1 で接続できたのは、`verify="certs/ca.crt"` で自分の CA を信頼すると指定したからです。本物の CA も偽の CA も、自己署名されている点は同じです。自己署名されているから信頼できるのではなく、クライアントがあらかじめ信頼すると決めた CA だけが、検証の起点になります。ブラウザで普段 HTTPS が使えるのは、ブラウザや OS にルート CA の証明書が最初から登録されているからです。

## まとめ

- 証明書は、公開鍵や持ち主の情報などに、CA が署名したもの
- CA の名前が同じでも、信頼している CA の公開鍵で署名を検証できなければ信頼できない
- ルート CA は、クライアントがあらかじめ信頼することで、証明書を検証するときの起点になる
- HTTPS では、証明書の署名だけでなく、接続先や有効期間、サーバーが対応する秘密鍵を持っていることも確かめる

## 参考

https://cryptography.io/en/latest/x509/

https://requests.readthedocs.io/en/latest/user/advanced/#ssl-cert-verification
