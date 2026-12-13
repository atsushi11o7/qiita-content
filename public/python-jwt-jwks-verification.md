---
title: Python で JWT と JWKS を使って公開鍵でトークンを検証してみた
tags:
  - Python
  - JWT
  - JWKS
  - FastAPI
  - 公開鍵暗号
private: false
updated_at: '2026-12-13T22:56:38+09:00'
id: fdd47629e5903809c8bf
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

前回の記事では、Python の `cryptography` ライブラリを使って、公開鍵と秘密鍵で署名と暗号化を実行しました。

https://qiita.com/atsushi11o7/items/58be67f96e552a7c2d40

前回は、検証に使う公開鍵が最初から手元にある前提で進めました。ただ、実際のシステムでは署名する側と検証する側は別のサーバーなので、公開鍵を相手に渡す方法を考える必要があります。

今回はその例として、JWT と JWKS を使います。FastAPI で JWT を発行するサーバーと検証するサーバーを別々に立てて、動かしてみました。

内容は次のとおりです。

1. JWT の仕組み
2. JWT を発行して検証する
3. JWKS で公開鍵を配る

### 環境

- Python 3.12
- PyJWT 2.15.1（`pip install "pyjwt[crypto]"`）
- cryptography 51.0.1
- FastAPI 0.165.1
- uvicorn 0.55.0
- requests 2.34.2

```bash
pip install "pyjwt[crypto]" fastapi uvicorn requests
```

## JWT の仕組み

JWT（JSON Web Token）は、JSON 形式の情報をコンパクトな文字列として表現するための仕様です。署名や暗号化を組み合わせることで、情報の改ざん検知や秘匿ができます。今回は、署名付きの JWT（JWS 形式）を扱います。

ログインに成功すると、認証サーバーが「この人は alice で、有効期限は5分後」という情報に秘密鍵で署名して渡します。ユーザーは以降、API を呼ぶたびにこの JWT を送り、API 側は署名や有効期限などを検証します。

### 3つの部分

署名付き JWT は、`.` で区切られた3つの部分でできています。

| 部分 | 中身 |
|---|---|
| Header | 署名の方式（`alg`）など |
| Payload | トークンに載せる情報 |
| Signature | Header と Payload に対する署名 |

Header と Payload は、JSON を Base64URL という方式で変換しただけのものです。Base64URL は URL に入れても問題のない文字だけでデータを表すための変換で、暗号化ではありません。そのため、Header と Payload は誰でも読めます。

### クレーム

Payload に入れる項目は、クレームと呼ばれます。今回使うのは次のものです。

| クレーム | 意味 |
|---|---|
| `sub` | 誰についてのトークンか |
| `iat` | 発行した時刻 |
| `exp` | 有効期限 |
| `iss` | 発行したサーバー |
| `aud` | どのサービスに向けて発行したか |
| `role` | 独自に追加した項目 |

### alg

Header の `alg` には、どの署名方式とどのハッシュ関数を使ったかが入ります。今回使うのは次の2つです。

| alg | 署名方式 | ハッシュ関数 |
|---|---|---|
| `RS256` | RSASSA-PKCS1-v1_5 | SHA-256 |
| `EdDSA` | Ed25519 | 方式に組み込まれている（SHA-512） |

前回の記事では RSA の署名方式として PSS を使いましたが、`RS256` は PKCS#1 v1.5 という別の方式です。JWT には PSS を使う `PS256` という alg も定義されていますが、今回は広く使われている `RS256` を使います。

## JWT を発行して検証する

まずは1つのスクリプトの中で、JWT を発行して検証します。RS256 と EdDSA の両方で、次の4つのパターンを試します。

1. 正しい公開鍵で検証する
2. Payload の `role` を `user` から `admin` に書き換える（署名はそのまま）
3. 有効期限が切れたトークンを検証する
4. 別の人の公開鍵で検証する

```python
"""
JWT を発行して、検証する。

確かめること
1. JWT は「Header.Payload.Signature」の3つの部分でできている
2. Header と Payload は Base64URL でエンコードされているだけなので、誰でも読める
3. 秘密鍵で署名した JWT は、対になる公開鍵で検証できる
4. Payload を書き換える、期限が切れる、別の公開鍵を使う、のどれでも検証に失敗する
"""
import base64
import json
from datetime import datetime, timedelta, timezone

import jwt
from cryptography.hazmat.primitives.asymmetric import ed25519, rsa


def b64url_decode(part: str) -> dict:
    # JWT では末尾の "=" (パディング) が省略されているので補ってからデコードする
    return json.loads(base64.urlsafe_b64decode(part + "=" * (-len(part) % 4)))


now = datetime.now(timezone.utc)
payload = {
    "sub": "alice",                       # 誰についてのトークンか
    "role": "user",                       # 独自に追加した項目
    "iat": now,                           # 発行した時刻
    "exp": now + timedelta(minutes=5),    # 有効期限
}

for alg, private_key, other_key in [
    ("RS256", rsa.generate_private_key(public_exponent=65537, key_size=2048),
              rsa.generate_private_key(public_exponent=65537, key_size=2048)),
    ("EdDSA", ed25519.Ed25519PrivateKey.generate(), ed25519.Ed25519PrivateKey.generate()),
]:
    public_key = private_key.public_key()
    print(f"===== {alg} =====")

    # 秘密鍵で署名して JWT を発行する
    token = jwt.encode(payload, private_key, algorithm=alg)
    header_b64, payload_b64, signature_b64 = token.split(".")
    print(f"JWT: {token[:60]}...（全 {len(token)} 文字）")
    print(f"  Header   : {b64url_decode(header_b64)}")
    print(f"  Payload  : {b64url_decode(payload_b64)}")
    print(f"  Signature: {signature_b64[:40]}...")

    def check(label: str, tok: str, key) -> None:
        try:
            # 受け付けるアルゴリズムは、検証する側が決めて指定する
            claims = jwt.decode(tok, key, algorithms=[alg])
            print(f"{label:<28} → 成功 (sub={claims['sub']}, role={claims['role']})")
        except jwt.InvalidTokenError as e:
            print(f"{label:<28} → 失敗 ({type(e).__name__})")

    # 1. そのまま検証する
    check("1. 正しい公開鍵で検証", token, public_key)

    # 2. Payload の role を admin に書き換える (署名はそのまま)
    forged_payload = base64.urlsafe_b64encode(
        json.dumps({**b64url_decode(payload_b64), "role": "admin"}).encode()
    ).rstrip(b"=").decode()
    check("2. role を admin に改ざん", f"{header_b64}.{forged_payload}.{signature_b64}", public_key)

    # 3. 有効期限が切れたトークン
    expired = jwt.encode({**payload, "exp": now - timedelta(seconds=1)}, private_key, algorithm=alg)
    check("3. 有効期限切れ", expired, public_key)

    # 4. 別の人の公開鍵で検証する
    check("4. 別の公開鍵で検証", token, other_key.public_key())
    print()
```

```text
===== RS256 =====
JWT: eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJhbGljZSIsInJ...（全 464 文字）
  Header   : {'alg': 'RS256', 'typ': 'JWT'}
  Payload  : {'sub': 'alice', 'role': 'user', 'iat': 1797165307, 'exp': 1797165607}
  Signature: VzKAPur-u0UEQ2m1T9Fly1BYBjCGxcAiZv53_2_A...
1. 正しい公開鍵で検証                 → 成功 (sub=alice, role=user)
2. role を admin に改ざん         → 失敗 (InvalidSignatureError)
3. 有効期限切れ                    → 失敗 (ExpiredSignatureError)
4. 別の公開鍵で検証                  → 失敗 (InvalidSignatureError)

===== EdDSA =====
JWT: eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJhbGljZSIsInJ...（全 208 文字）
  Header   : {'alg': 'EdDSA', 'typ': 'JWT'}
  Payload  : {'sub': 'alice', 'role': 'user', 'iat': 1797165307, 'exp': 1797165607}
  Signature: dcsihaYMb4iZ1Xg1w243ADnPziTi_Vxubb6NN97l...
1. 正しい公開鍵で検証                 → 成功 (sub=alice, role=user)
2. role を admin に改ざん         → 失敗 (InvalidSignatureError)
3. 有効期限切れ                    → 失敗 (ExpiredSignatureError)
4. 別の公開鍵で検証                  → 失敗 (InvalidSignatureError)
```

- Header と Payload は、デコードするだけで中身が読めました
- `role` を書き換えると、署名と合わなくなるので検証に失敗します
- 有効期限が切れると、署名が正しくても検証に失敗します。PyJWT は `exp` を自動で確かめます

前回の記事で試した署名と検証が、そのまま JWT の中で使われています。

ここから先の例では `RS256` だけを使います。JWKS では公開鍵を JWK という JSON 形式に変換しますが、PyJWT で Ed25519 の鍵を JWK に変換するには RSA とは別の実装が必要になるため、今回は省略します。

## JWKS で公開鍵を配る

ここからは、JWT を発行するサーバーと検証するサーバーを分けます。

| サーバー | 役割 | 持っている鍵 |
|---|---|---|
| 認証サーバー（ポート 8001） | ユーザー名とパスワードを確かめて、JWT を発行する | 秘密鍵と公開鍵 |
| API サーバー（ポート 8002） | 受け取った JWT を検証する | 秘密鍵は持たない |

API サーバーが JWT を検証するには認証サーバーの公開鍵が必要です。この公開鍵を JSON 形式で表現するための仕様が JWKS です。

### JWK と JWKS

- JWK（JSON Web Key）：鍵を JSON で表したもの。公開鍵だけでなく秘密鍵や共通鍵も表現できますが、今回は RSA の公開鍵（`n` と `e` という2つの値）を扱います
- JWKS（JSON Web Key Set）：JWK を複数まとめたもの。`{"keys": [JWK, JWK, ...]}` の形です

認証サーバーは公開鍵を JWKS の形にして `/.well-known/jwks.json` で公開し、API サーバーはそこから公開鍵を取ってきて JWT を検証します（このパスは慣習的によく使われていますが、仕様で固定されているわけではありません）。どの鍵で署名したかは、JWT の Header に `kid`（鍵の ID）を入れて伝えます。

### 認証サーバー

```python
"""
認証サーバー: ログインしたユーザーに JWT を発行し、検証用の公開鍵を JWKS で公開する。

- POST /login                 : ユーザー名とパスワードを確かめて、秘密鍵で署名した JWT を返す
- GET  /.well-known/jwks.json : 検証に使う公開鍵の一覧 (JWKS) を返す

起動: uvicorn auth_server:app --port 8001
"""
import secrets
from datetime import datetime, timedelta, timezone

import jwt
from cryptography.hazmat.primitives.asymmetric import rsa
from fastapi import FastAPI, HTTPException
from jwt.algorithms import RSAAlgorithm
from pydantic import BaseModel

ISSUER = "http://localhost:8001"   # 発行者 (iss)
AUDIENCE = "my-api"                # このトークンを受け取ってよい相手 (aud)

# 学習用のユーザー。実際にはパスワードはハッシュ化して保存する
USERS = {"alice": {"password": "alice-password", "role": "user"}}

# 起動時に鍵ペアを作る。kid は鍵を見分けるための ID (Key ID)
KID = secrets.token_hex(4)
PRIVATE_KEY = rsa.generate_private_key(public_exponent=65537, key_size=2048)

app = FastAPI()


class LoginRequest(BaseModel):
    username: str
    password: str


@app.post("/login")
def login(req: LoginRequest):
    user = USERS.get(req.username)
    if user is None or not secrets.compare_digest(user["password"], req.password):
        raise HTTPException(status_code=401, detail="ユーザー名かパスワードが違います")

    now = datetime.now(timezone.utc)
    token = jwt.encode(
        {
            "iss": ISSUER,
            "aud": AUDIENCE,
            "sub": req.username,
            "role": user["role"],
            "iat": now,
            "exp": now + timedelta(minutes=5),
        },
        PRIVATE_KEY,
        algorithm="RS256",
        headers={"kid": KID},  # どの鍵で署名したかを Header に書いておく
    )
    return {"access_token": token, "token_type": "Bearer"}


@app.get("/.well-known/jwks.json")
def jwks():
    # 公開鍵を JWK (JSON 形式の鍵) に変換する。秘密鍵の情報は含まれない
    jwk = RSAAlgorithm.to_jwk(PRIVATE_KEY.public_key(), as_dict=True)
    return {"keys": [{**jwk, "kid": KID, "use": "sig", "alg": "RS256"}]}
```

### API サーバー

```python
"""
API サーバー: JWT を受け取り、認証サーバーの JWKS から取ってきた公開鍵で検証する。
このサーバーは秘密鍵を一切持たない。

- GET /me : Authorization: Bearer <JWT> を検証し、ログインしているユーザーの情報を返す

起動: uvicorn api_server:app --port 8002
"""
import jwt
from fastapi import FastAPI, Header, HTTPException

ISSUER = "http://localhost:8001"
AUDIENCE = "my-api"
JWKS_URL = "http://localhost:8001/.well-known/jwks.json"


class LoggingJWKClient(jwt.PyJWKClient):
    """JWKS を取りに行ったタイミングが分かるように、ログを出す PyJWKClient"""

    def fetch_data(self):
        data = super().fetch_data()
        print(f"[api] JWKS を取得しました kid={[k['kid'] for k in data['keys']]}")
        return data


# JWKS はキャッシュされ、キャッシュの期限切れや
# 対応する kid が見つからない場合に再取得される
jwks_client = LoggingJWKClient(JWKS_URL)
app = FastAPI()


@app.get("/me")
def me(authorization: str = Header(default="")):
    if not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="トークンがありません")
    token = authorization.removeprefix("Bearer ")

    try:
        # 1. JWT の Header の kid に合う公開鍵を JWKS から探す
        signing_key = jwks_client.get_signing_key_from_jwt(token)
        # 2. その公開鍵で検証する。アルゴリズム・発行者・宛先と、必須クレームの有無を確かめる
        claims = jwt.decode(
            token,
            signing_key.key,
            algorithms=["RS256"],
            issuer=ISSUER,
            audience=AUDIENCE,
            options={"require": ["exp", "iat", "iss", "aud", "sub", "role"]},
        )
    except jwt.PyJWTError as e:
        raise HTTPException(status_code=401, detail=f"トークンが不正です ({type(e).__name__})")

    return {"message": f"こんにちは、{claims['sub']} さん", "role": claims["role"], "kid": signing_key.key_id}
```

`PyJWKClient` は、JWKS の URL から公開鍵を取ってきて、JWT の Header の `kid` に合う鍵を選んでくれます。JWKS をいつ取りに行ったかが分かるように、`fetch_data()` を上書きしてログを出しています。

`issuer`、`audience` を指定することで、別の認証サーバーや別のサービス向けに発行された JWT を誤って受け入れないようにしています。また `options={"require": [...]}` では、指定したクレームが必ず含まれていることも確かめています。PyJWT は `exp` があれば期限切れを自動で確認しますが、クレームそのものの有無はデフォルトでは必須にしていないため、明示的に指定しています。

JWT は、HTTP の `Authorization` ヘッダーに `Bearer <JWT>` の形で入れて送ります。

### 呼び出す側

認証サーバーにログインして JWT をもらい、API サーバーを呼び出すスクリプトです。

```python
"""
認証サーバーと API サーバーを順番に呼び出して、JWT と JWKS の流れを確かめる。

先に2つのサーバーを起動しておく:
  uvicorn auth_server:app --port 8001
  uvicorn api_server:app --port 8002
"""
import base64
import json

import jwt
import requests

AUTH = "http://localhost:8001"
API = "http://localhost:8002"


def login() -> str:
    res = requests.post(f"{AUTH}/login", json={"username": "alice", "password": "alice-password"})
    res.raise_for_status()
    return res.json()["access_token"]


def call_me(label: str, token: str | None) -> None:
    headers = {"Authorization": f"Bearer {token}"} if token else {}
    res = requests.get(f"{API}/me", headers=headers)
    print(f"{label:<36} → {res.status_code} {res.json()}")


def tamper_role(token: str) -> str:
    # Payload の role を admin に書き換える (署名はそのまま)
    header, payload, signature = token.split(".")
    claims = json.loads(base64.urlsafe_b64decode(payload + "=" * (-len(payload) % 4)))
    claims["role"] = "admin"
    forged = base64.urlsafe_b64encode(json.dumps(claims).encode()).rstrip(b"=").decode()
    return f"{header}.{forged}.{signature}"


print("--- JWKS の中身 ---")
for key in requests.get(f"{AUTH}/.well-known/jwks.json").json()["keys"]:
    print({k: (v[:20] + "..." if len(v) > 20 else v) for k, v in key.items()})

print("\n--- ログインして API を呼ぶ ---")
token = login()
print("発行された JWT の Header:", jwt.get_unverified_header(token))
call_me("1. 正しいトークン", token)
call_me("2. トークンなし", None)
call_me("3. role を admin に改ざん", tamper_role(token))
```

### 実行してみる

ターミナルを3つ使います。

```bash
# ターミナル1
uvicorn auth_server:app --port 8001

# ターミナル2
uvicorn api_server:app --port 8002

# ターミナル3
python client.py
```

```text
--- JWKS の中身 ---
{'kty': 'RSA', 'key_ops': ['verify'], 'n': 'jj6TCIVuU2GMbfqiIQ03...', 'e': 'AQAB', 'kid': 'f99551e4', 'use': 'sig', 'alg': 'RS256'}

--- ログインして API を呼ぶ ---
発行された JWT の Header: {'alg': 'RS256', 'kid': 'f99551e4', 'typ': 'JWT'}
1. 正しいトークン                           → 200 {'message': 'こんにちは、alice さん', 'role': 'user', 'kid': 'f99551e4'}
2. トークンなし                            → 401 {'detail': 'トークンがありません'}
3. role を admin に改ざん                 → 401 {'detail': 'トークンが不正です (InvalidSignatureError)'}
```

```text
[api] JWKS を取得しました kid=['f99551e4']
INFO:     127.0.0.1:57004 - "GET /me HTTP/1.1" 200 OK
INFO:     127.0.0.1:57016 - "GET /me HTTP/1.1" 401 Unauthorized
INFO:     127.0.0.1:57024 - "GET /me HTTP/1.1" 401 Unauthorized
```

- JWKS には公開鍵の値（`n`、`e`）と `kid` が入っていて、秘密鍵の情報はありません
- 正しいトークンなら `200`、トークンがない場合や `role` を書き換えた場合は `401` になりました。単一プロセスで確認したのと同じ結果が、サーバーを分けても得られています
- API サーバーが JWKS を取りに行ったのは最初の1回だけで、その後はキャッシュを使っています（`PyJWKClient` はデフォルトで 300 秒間キャッシュします）

API サーバーは秘密鍵を持たずに、JWT が認証サーバーの発行したものかどうかを確かめられました。

### 鍵の入れ替えについて

秘密鍵は、漏れたときの被害を小さくするために定期的に入れ替えます。JWKS には複数の公開鍵を載せられるので、入れ替えの間は古い鍵と新しい鍵を両方載せておけば、入れ替え前に発行した JWT も検証できます。`kid` は、そのときにどの鍵を使うかを選ぶためのものです。

## まとめ

- JWT の Header と Payload は誰でも読めるが、書き換えると検証に失敗する
- JWKS を使うと、署名する側だけが秘密鍵を持ち、検証する側には公開鍵だけを配れる
- 検証では署名だけでなく、`exp`、`iss`、`aud`、必須クレームの有無も確かめる

### 補足：JWKS の取得には HTTPS を使う

今回は手元で試すために、JWKS を `http://localhost:8001` から取得しました。実際のシステムでは、あらかじめ信頼する認証サーバーの JWKS の URL を設定し、HTTPS で取得します。HTTP のままだと、通信の途中で JWKS を攻撃者の公開鍵にすり替えられるおそれがあります。

HTTPS では、証明書と CA（認証局）の仕組みによって通信相手を確認し、通信内容の改ざんも防いでいます。

## 参考

https://pyjwt.readthedocs.io/en/stable/

https://www.rfc-editor.org/rfc/rfc7519

https://www.rfc-editor.org/rfc/rfc7517
