---
title: Python で公開鍵と秘密鍵を使って署名と暗号化を実行してみた
tags:
  - Python
  - 暗号
  - 公開鍵暗号
  - cryptography
  - Security
private: false
updated_at: '2026-12-06T19:41:43+09:00'
id: 58be67f96e552a7c2d40
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

公開鍵暗号については、基本情報技術者試験などで学びました。また、HTTPS や SSH など、公開鍵暗号が利用されている技術にも普段から触れています。

しかし、自分で鍵を生成したり、署名や暗号化の処理を実装したりしたことはなく、知識としては知っていても、具体的な処理の流れを十分に理解できていませんでした。

そこで今回は、Python の cryptography ライブラリを使って、実際に鍵の生成から署名・検証、暗号化・復号までの処理を実装し、公開鍵と秘密鍵の役割を整理してみました。

内容は次のとおりです。

1. 公開鍵と秘密鍵の仕組み
2. 署名と検証
3. 暗号化と復号（ハイブリッド暗号、X25519 による鍵交換まで）

### 環境

- Python 3.12
- cryptography 51.0.1（`pip install cryptography`）

## 公開鍵と秘密鍵の仕組み

公開鍵暗号では、対になる2つの鍵を使います。

- 秘密鍵：本人だけが持ち、誰にも見せない鍵
- 公開鍵：誰に渡しても構わない鍵

2つの鍵は数学的につながっていて、秘密鍵で行った処理は対になる公開鍵でしか確かめられず、公開鍵で行った処理は対になる秘密鍵でしか元に戻せません。そして、公開鍵を見ても秘密鍵は分かりません。

### 鍵の使い方：署名と暗号化

公開鍵と秘密鍵の使い方として、まず次の2つを扱います。

| | 秘密鍵を使う | 公開鍵を使う | 目的 |
|---|---|---|---|
| 署名 | 署名する | 検証する | 改ざんされていないこと、誰が作ったかを確かめる |
| 暗号化 | 復号する | 暗号化する | 秘密鍵を持つ人だけが読めるようにする |

ポイントは、署名と暗号化で鍵の使い方が逆になることです。

- 署名：自分の秘密鍵で署名し、受け取った相手は署名した人の公開鍵で検証する
- 暗号化：相手の公開鍵で暗号化し、相手は相手自身の秘密鍵で復号する

どちらの場合も、秘密鍵を使う操作ができるのは本人だけ、という点は同じです。

### この記事で使う2つの方式：RSA と Ed25519

公開鍵暗号にはいくつかの方式があり、この記事では次の2つを使います。

| | RSA | Ed25519 |
|---|---|---|
| 登場 | 1977年。最も古くから使われている | 2011年ごろ。比較的新しい |
| 仕組みの土台 | 大きな数の素因数分解が難しいこと | 楕円曲線上の離散対数問題が難しいこと |
| できること | 署名と暗号化の両方 | 署名だけ（暗号化はできない） |
| 鍵や署名の大きさ | 大きい（鍵は 2048 bit 以上が一般的） | 小さい |
| 使われている場所の例 | HTTPS の証明書、古くからあるシステム全般 | SSH の鍵（`ssh-keygen -t ed25519`）、新しく作られるシステム |

RSA は今でも広く使われている基本の方式で、Ed25519 は、より小さな鍵と速い計算で高い安全性を実現できるので、最近の主流になっている方式です。署名ではこの2つを比べながら試し、暗号化では RSA を使います。

### 署名の土台になっているハッシュ関数

署名では、データそのものではなく、データのハッシュ値に対して計算します。まずはハッシュ関数の性質を確かめておきます。

```python
"""
署名の土台になっているハッシュ関数の性質を確かめる。

- 入力が1文字違うだけで、ハッシュ値はまったく別物になる
- 入力の長さに関係なく、ハッシュ値の長さは一定
→ 署名では「データそのもの」ではなく「データのハッシュ値」に対して計算する
"""
import hashlib

for text in ["100円振り込みます", "1000000円振り込みます", "100円振り込みます" * 1000]:
    digest = hashlib.sha256(text.encode()).hexdigest()
    shown = text if len(text) < 30 else text[:20] + f"...(全{len(text)}文字)"
    print(f"{shown:<32} → {digest}")
```

```text
100円振り込みます                       → 56cce21565de40682b5a87e9b8486a3ccdfa075c8b72925ea190ba90dccc8c09
1000000円振り込みます                   → 9e0240bacc01c4651e5dad457a8a09b9b138c6a5469ae0b5654bf988799f9f3f
100円振り込みます100円振り込みます...(全10000文字) → b3700d38ed2365343de5adabfe2521eae8b852f50ed2c828c6ecebdf889eb255
```

- 「0」が4つ増えただけで、ハッシュ値はまったく別物になります
- 10000文字のデータでも、ハッシュ値の長さは同じです（SHA-256 なら 32 bytes）

そのため、どんなに大きなデータでも、ハッシュ値に署名すれば「データ全体」に署名したのと同じ効果があります。

## 署名と検証

### 鍵ペアを作る

RSA と Ed25519 の鍵ペアを作ります。Ed25519 は、後で「別の人の鍵」として使うために、もう1組作っておきます。

```python
"""
鍵ペアを作る。

- RSA (2048 bit) と Ed25519 の2種類を作る
- 「別の人の鍵」として、もう1組の Ed25519 も作る（後で検証スクリプトで使う）
- 公開鍵は、秘密鍵から計算して取り出している点に注目
"""
from pathlib import Path

from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.primitives.asymmetric import ed25519, rsa

KEY_DIR = Path(__file__).parent / "keys"
KEY_DIR.mkdir(exist_ok=True)


def save(name: str, private_key) -> None:
    private_pem = private_key.private_bytes(
        encoding=serialization.Encoding.PEM,
        format=serialization.PrivateFormat.PKCS8,
        encryption_algorithm=serialization.NoEncryption(),  # 学習用なのでパスワードなし
    )
    # 秘密鍵から公開鍵を取り出す
    public_pem = private_key.public_key().public_bytes(
        encoding=serialization.Encoding.PEM,
        format=serialization.PublicFormat.SubjectPublicKeyInfo,
    )
    (KEY_DIR / f"{name}_private.pem").write_bytes(private_pem)
    (KEY_DIR / f"{name}_public.pem").write_bytes(public_pem)
    print(f"[{name}] 秘密鍵 {len(private_pem)} bytes / 公開鍵 {len(public_pem)} bytes")

save("rsa", rsa.generate_private_key(public_exponent=65537, key_size=2048))
save("ed25519", ed25519.Ed25519PrivateKey.generate())
save("other_ed25519", ed25519.Ed25519PrivateKey.generate())  # 別の人の鍵

print(f"鍵を {KEY_DIR.name}/ に保存しました")
```

```text
[rsa] 秘密鍵 1704 bytes / 公開鍵 451 bytes
[ed25519] 秘密鍵 119 bytes / 公開鍵 113 bytes
[other_ed25519] 秘密鍵 119 bytes / 公開鍵 113 bytes
鍵を keys/ に保存しました
```

ここで注目したいのは `private_key.public_key()` です。公開鍵は、秘密鍵から計算して取り出しています。秘密鍵のデータには公開鍵の情報も含まれているので、秘密鍵があれば公開鍵はいつでも作れます。逆に、公開鍵から秘密鍵を作ることはできません（RSA の場合、それには公開鍵に含まれる巨大な数を素因数分解する必要があり、現実的な時間ではできません）。

また、Ed25519 の鍵は RSA よりずっと小さいことが分かります。セキュリティ強度も、Ed25519（約128 bit）の方が本記事で使う RSA-2048（約112 bit）より高いとされています。

### 署名と検証の関数

署名と検証の処理は、RSA と Ed25519 で少しだけ書き方が違います。共通の関数としてまとめておき、この後のスクリプトはここから読み込んで使います。同じフォルダに置いてください。

```python
"""RSA と Ed25519 の署名・検証をまとめた共通の関数。"""
from pathlib import Path

from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import ed25519, padding, rsa

KEY_DIR = Path(__file__).parent / "keys"

# RSA の署名方式: 現在推奨される PSS + SHA-256
RSA_PADDING = padding.PSS(mgf=padding.MGF1(hashes.SHA256()), salt_length=padding.PSS.MAX_LENGTH)


def load_private_key(name: str):
    return serialization.load_pem_private_key((KEY_DIR / f"{name}_private.pem").read_bytes(), password=None)


def load_public_key(name: str):
    return serialization.load_pem_public_key((KEY_DIR / f"{name}_public.pem").read_bytes())


def sign(private_key, message: bytes) -> bytes:
    if isinstance(private_key, rsa.RSAPrivateKey):
        # 内部で message の SHA-256 ハッシュを計算し、そのハッシュに署名する
        return private_key.sign(message, RSA_PADDING, hashes.SHA256())
    if isinstance(private_key, ed25519.Ed25519PrivateKey):
        # Ed25519 はハッシュ関数 (SHA-512) が方式に組み込まれているので指定不要
        return private_key.sign(message)
    raise TypeError(f"未対応の鍵: {type(private_key)}")


def verify(public_key, message: bytes, signature: bytes) -> bool:
    try:
        if isinstance(public_key, rsa.RSAPublicKey):
            public_key.verify(signature, message, RSA_PADDING, hashes.SHA256())
        elif isinstance(public_key, ed25519.Ed25519PublicKey):
            public_key.verify(signature, message)
        else:
            raise TypeError(f"未対応の鍵: {type(public_key)}")
        return True
    except InvalidSignature:
        return False
```

- RSA では、パディング方式（PSS）とハッシュ関数（SHA-256）を自分で指定します。古い方式の PKCS#1 v1.5 もまだ広く使われていますが、新しく作るなら PSS が推奨されています
- Ed25519 は、方式の中でハッシュ関数まで決まっているので、`sign(message)` と書くだけです。選択肢が少ないので、使い方を間違えにくいのも Ed25519 の良いところです

### ファイルに署名して、検証する

署名するスクリプトと、検証するスクリプトです。

```python
"""
メッセージに秘密鍵で署名する。

使い方: python sign.py <rsa|ed25519> <メッセージのファイル>
→ <メッセージのファイル>.<鍵の名前>.sig に署名を保存する
"""
import sys
from pathlib import Path

from common import load_private_key, sign

key_name, message_path = sys.argv[1], Path(sys.argv[2])

private_key = load_private_key(key_name)
message = message_path.read_bytes()
signature = sign(private_key, message)

sig_path = message_path.with_name(f"{message_path.name}.{key_name}.sig")
sig_path.write_bytes(signature)

print(f"メッセージ: {message.decode()!r}")
print(f"署名 ({len(signature)} bytes): {signature.hex()[:64]}...")
print(f"→ {sig_path} に保存しました")
```

```python
"""
署名を公開鍵で検証する。

使い方: python verify.py <署名に使った鍵の名前> <メッセージのファイル> [検証に使う公開鍵の名前]
  例) python verify.py ed25519 message.txt                 ← 正しい公開鍵で検証
      python verify.py ed25519 message.txt other_ed25519   ← 別の人の公開鍵で検証
"""
import sys
from pathlib import Path

from common import load_public_key, verify

signed_key_name, message_path = sys.argv[1], Path(sys.argv[2])
public_key_name = sys.argv[3] if len(sys.argv) > 3 else signed_key_name

message = message_path.read_bytes()
signature = message_path.with_name(f"{message_path.name}.{signed_key_name}.sig").read_bytes()
public_key = load_public_key(public_key_name)

ok = verify(public_key, message, signature)
print(f"メッセージ: {message.decode()!r}")
print(f"検証に使った公開鍵: {public_key_name}")
print("結果:", "検証成功 (改ざんされておらず、対になる秘密鍵で署名されている)" if ok else "検証失敗")
```

署名して検証すると成功し、別の人の公開鍵で検証したり、メッセージを書き換えたりすると失敗します。

```bash
$ echo "100円振り込みます" > message.txt
$ python sign.py ed25519 message.txt
署名 (64 bytes): a95ea88a31e57e7c23660c6155d27767c20926003ec104915d347596db10577b...
→ message.txt.ed25519.sig に保存しました
$ python verify.py ed25519 message.txt
結果: 検証成功 (改ざんされておらず、対になる秘密鍵で署名されている)

# 別の人の公開鍵で検証すると失敗する
$ python verify.py ed25519 message.txt other_ed25519
結果: 検証失敗

# メッセージを書き換えても失敗する
$ echo "1000000円振り込みます" > message.txt
$ python verify.py ed25519 message.txt
結果: 検証失敗
```

### 4つのパターンをまとめて確かめる

Alice（署名する本人）と Mallory（別人）を登場させて、4つのパターンを RSA と Ed25519 の両方でまとめて試します。

```python
"""
署名と検証のまとめ: 4つのパターンを一度に確かめる。

使い方: python demo.py

1. 正しいメッセージを、正しい公開鍵で検証する     → 成功
2. メッセージを改ざんしてから検証する             → 失敗
3. 別の人の公開鍵で検証する                       → 失敗
4. 署名を1ビットだけ変えてから検証する            → 失敗
"""
from cryptography.hazmat.primitives.asymmetric import ed25519, rsa

from common import sign, verify

message = "100円振り込みます".encode()
tampered = "1000000円振り込みます".encode()

for name, alice, mallory in [
    ("RSA", rsa.generate_private_key(public_exponent=65537, key_size=2048),
            rsa.generate_private_key(public_exponent=65537, key_size=2048)),
    ("Ed25519", ed25519.Ed25519PrivateKey.generate(), ed25519.Ed25519PrivateKey.generate()),
]:
    signature = sign(alice, message)  # Alice が自分の秘密鍵で署名する
    broken_signature = bytes([signature[0] ^ 0x01]) + signature[1:]

    print(f"===== {name} (署名の長さ: {len(signature)} bytes) =====")
    cases = [
        ("1. 正しいメッセージ + Alice の公開鍵", alice.public_key(), message, signature),
        ("2. 改ざんしたメッセージ + Alice の公開鍵", alice.public_key(), tampered, signature),
        ("3. 正しいメッセージ + 別人 (Mallory) の公開鍵", mallory.public_key(), message, signature),
        ("4. 1ビット壊した署名 + Alice の公開鍵", alice.public_key(), message, broken_signature),
    ]
    for label, public_key, msg, sig in cases:
        print(f"{label:<40} → {'成功' if verify(public_key, msg, sig) else '失敗'}")
    print()
```

```text
===== RSA (署名の長さ: 256 bytes) =====
1. 正しいメッセージ + Alice の公開鍵                 → 成功
2. 改ざんしたメッセージ + Alice の公開鍵               → 失敗
3. 正しいメッセージ + 別人 (Mallory) の公開鍵          → 失敗
4. 1ビット壊した署名 + Alice の公開鍵                → 失敗

===== Ed25519 (署名の長さ: 64 bytes) =====
1. 正しいメッセージ + Alice の公開鍵                 → 成功
2. 改ざんしたメッセージ + Alice の公開鍵               → 失敗
3. 正しいメッセージ + 別人 (Mallory) の公開鍵          → 失敗
4. 1ビット壊した署名 + Alice の公開鍵                → 失敗
```

検証が成功するのは、メッセージも署名も一切変わっておらず、かつ対になる公開鍵を使ったときだけです。つまり、検証に成功すれば次の2つが同時に確かめられます。

- 完全性：メッセージが改ざんされていない
- 真正性：Alice の秘密鍵を持つ人（＝Alice）が署名した

署名の長さも、RSA の 256 bytes に対して Ed25519 は 64 bytes と、かなり小さくなっています。

## 暗号化と復号

### RSA で暗号化してみる

今度は、Alice が Bob に秘密のメッセージを送る場面です。Alice は Bob の公開鍵で暗号化し、Bob は自分の秘密鍵で復号します。RSA の暗号化には、現在推奨されている OAEP という方式を使います。

```python
"""
RSA の公開鍵で暗号化し、秘密鍵で復号する (RSA-OAEP)。

確かめること
1. 公開鍵で暗号化したものは、対になる秘密鍵で復号できる
2. 別の人の秘密鍵では復号できない
3. 同じ平文を2回暗号化しても、暗号文は毎回変わる (OAEP は乱数を混ぜるため)
4. RSA で直接暗号化できるデータの大きさには上限がある
"""
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding, rsa

OAEP = padding.OAEP(mgf=padding.MGF1(algorithm=hashes.SHA256()), algorithm=hashes.SHA256(), label=None)

bob = rsa.generate_private_key(public_exponent=65537, key_size=2048)      # 受け取る人
mallory = rsa.generate_private_key(public_exponent=65537, key_size=2048)  # 盗み見たい人

message = "口座番号は 1234567 です".encode()

# Alice は Bob の「公開鍵」で暗号化する
ciphertext = bob.public_key().encrypt(message, OAEP)
print(f"平文   : {message.decode()}")
print(f"暗号文 : {ciphertext.hex()[:64]}... ({len(ciphertext)} bytes)")

# 1. Bob は自分の「秘密鍵」で復号する
print("\n1. Bob の秘密鍵で復号      →", bob.decrypt(ciphertext, OAEP).decode())

# 2. Mallory の秘密鍵では復号できない
try:
    mallory.decrypt(ciphertext, OAEP)
    print("2. Mallory の秘密鍵で復号  → 復号できてしまった")
except ValueError:
    print("2. Mallory の秘密鍵で復号  → 復号できない")

# 3. 同じ平文でも暗号文は毎回変わる
again = bob.public_key().encrypt(message, OAEP)
print("3. 同じ平文をもう一度暗号化 →", "暗号文は別物" if again != ciphertext else "同じ暗号文")
print(f"   1回目: {ciphertext.hex()[:32]}...")
print(f"   2回目: {again.hex()[:32]}...")

# 4. 直接暗号化できる大きさの上限
#    RSA の法（modulus）の長さ 256 bytes - 2 * ハッシュの長さ 32 bytes - 2 = 190 bytes
limit = bob.key_size // 8 - 2 * hashes.SHA256.digest_size - 2
print(f"\n4. 直接暗号化できる上限: {limit} bytes")
for size in [limit, limit + 1]:
    try:
        bob.public_key().encrypt(b"x" * size, OAEP)
        print(f"   {size} bytes → 暗号化できる")
    except ValueError:
        print(f"   {size} bytes → 大きすぎて暗号化できない")
```

```text
平文   : 口座番号は 1234567 です
暗号文 : 4736bf79ebf7a8f5c2ef51bbdb449a33382c15db00379bac5a75d47be8941d34... (256 bytes)

1. Bob の秘密鍵で復号      → 口座番号は 1234567 です
2. Mallory の秘密鍵で復号  → 復号できない
3. 同じ平文をもう一度暗号化 → 暗号文は別物
   1回目: 4736bf79ebf7a8f5c2ef51bbdb449a33...
   2回目: 3ffe31bd8b2e6cdabc5b1b532dca30a7...

4. 直接暗号化できる上限: 190 bytes
   190 bytes → 暗号化できる
   191 bytes → 大きすぎて暗号化できない
```

ここまでで確認できたのは、次のとおりです。

1. Bob の秘密鍵で、元のメッセージに戻せる
2. 別人（Mallory）の秘密鍵では復号できない
3. 同じ平文を暗号化しても、暗号文は毎回変わる。OAEP は暗号化のたびに乱数を混ぜているためです。もし毎回同じ暗号文になると、「この暗号文は前に見た『はい』と同じだ」のように推測されてしまいます
4. RSA で直接暗号化できるのは、190 bytes まで（2048 bit の鍵と OAEP + SHA-256 の場合）

190 bytes では、ちょっとした文章でもすぐに超えてしまいます。さらに、RSA の計算は重いので、大きなデータを細かく分けて暗号化するのも現実的ではありません。では、実際のシステムではどうしているのでしょうか。

### ハイブリッド暗号

答えは、データ本体は共通鍵暗号（AES）で暗号化し、その共通鍵だけを公開鍵で暗号化する、という組み合わせです。これをハイブリッド暗号と呼びます。

```text
【Alice（送る側）】
  1. 使い捨ての共通鍵（AES-256、32 bytes）をランダムに作る
  2. nonce を生成し、共通鍵でデータ本体を暗号化する
  3. 共通鍵だけを Bob の公開鍵で暗号化する（32 bytes なので 190 bytes に収まる）
  4. 「暗号化した共通鍵」「nonce」「暗号化したデータ」をセットで送る

【Bob（受け取る側）】
  1. 自分の秘密鍵で、共通鍵を復号する
  2. その共通鍵で、データ本体を復号する
```

共通鍵暗号は速く、RSA に比べてはるかに大きなデータを扱えます。一方で「共通鍵をどうやって安全に相手に渡すか」が問題になりますが、そこを公開鍵暗号で解決しています。お互いの得意なところを組み合わせているわけです。

```python
"""
ハイブリッド暗号: 大きなデータを、共通鍵 (AES) と公開鍵 (RSA) を組み合わせて暗号化する。

送る側 (Alice)
  1. 使い捨ての共通鍵 (AES-256) をランダムに作る
  2. nonce を生成し、共通鍵でデータ本体を暗号化する (AES-GCM: 速い・RSA より大きなデータを扱える・改ざん検知つき)
  3. 共通鍵だけを Bob の公開鍵で暗号化する (32 bytes なので RSA の上限 190 bytes に収まる)
  4. 「暗号化した共通鍵」「nonce」「暗号化したデータ」をセットで送る

受け取る側 (Bob)
  1. 自分の秘密鍵で共通鍵を復号する
  2. その共通鍵でデータ本体を復号する
"""
import os

from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding, rsa
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

OAEP = padding.OAEP(mgf=padding.MGF1(algorithm=hashes.SHA256()), algorithm=hashes.SHA256(), label=None)

bob = rsa.generate_private_key(public_exponent=65537, key_size=2048)
bob_public_key = bob.public_key()  # Alice が持っているのはこれだけ


def alice_encrypt(data: bytes, recipient_public_key) -> dict:
    data_key = AESGCM.generate_key(bit_length=256)    # 1. 使い捨ての共通鍵
    nonce = os.urandom(12)                            #    同じ鍵で再利用してはいけない値
    encrypted_data = AESGCM(data_key).encrypt(nonce, data, None)          # 2.
    encrypted_key = recipient_public_key.encrypt(data_key, OAEP)          # 3.
    return {"encrypted_key": encrypted_key, "nonce": nonce, "encrypted_data": encrypted_data}  # 4.


def bob_decrypt(package: dict, private_key) -> bytes:
    data_key = private_key.decrypt(package["encrypted_key"], OAEP)        # 1.
    return AESGCM(data_key).decrypt(package["nonce"], package["encrypted_data"], None)  # 2.

# RSA では直接暗号化できない大きさ (約 1.3MB) のデータ
data = ("100円振り込みます。" * 50_000).encode()
package = alice_encrypt(data, bob_public_key)

print(f"元のデータ        : {len(data):>9,} bytes")
print(f"暗号化した共通鍵  : {len(package['encrypted_key']):>9,} bytes (RSA で暗号化)")
print(f"暗号化したデータ  : {len(package['encrypted_data']):>9,} bytes (AES-GCM で暗号化, +16 bytes は改ざん検知用のタグ)")

restored = bob_decrypt(package, bob)
print("\nBob が復号した結果が元のデータと一致するか →", "一致" if restored == data else "不一致")

# 暗号文の1ビットだけ反転させると、AES-GCM が改ざんを検知する
tampered = dict(package)
tampered["encrypted_data"] = bytes([package["encrypted_data"][0] ^ 0x01]) + package["encrypted_data"][1:]
try:
    bob_decrypt(tampered, bob)
    print("暗号文を1ビット改ざん → 復号できてしまった")
except InvalidTag:
    print("暗号文を1ビット改ざん → 改ざんを検知して復号を拒否")
```

```text
元のデータ        : 1,350,000 bytes
暗号化した共通鍵  :       256 bytes (RSA で暗号化)
暗号化したデータ  : 1,350,016 bytes (AES-GCM で暗号化, +16 bytes は改ざん検知用のタグ)

Bob が復号した結果が元のデータと一致するか → 一致
暗号文を1ビット改ざん → 改ざんを検知して復号を拒否
```

RSA では直接扱えなかった約 1.3MB のデータも、問題なく暗号化・復号できました。

もう1つのポイントは、共通鍵暗号に AES-GCM を使っていることです。AES-GCM は暗号化と同時に改ざん検知用のタグ（16 bytes）を付けてくれるので、暗号文が1バイトでも書き換えられると、復号の時点でエラーになります。暗号化だけでは「中身を読まれない」ことしか守れませんが、AES-GCM を使えば「書き換えられていない」ことも同時に確かめられます。

### X25519 による鍵交換

署名で使った Ed25519 は署名専用の方式で、暗号化の機能はありません。楕円曲線で暗号化をしたい場合は、X25519 という「鍵交換」の方式を使います。

- Alice は使い捨ての鍵ペアを作り、「自分の秘密鍵 × Bob の公開鍵」から共有の秘密を計算する
- Bob は「自分の秘密鍵 × Alice の使い捨て公開鍵」から、同じ共有の秘密を計算できる
- その共有の秘密から共通鍵を作り、AES-GCM で暗号化する

```python
"""
Ed25519 は署名専用で、暗号化には使えない。
楕円曲線で暗号化したいときは、X25519 という「鍵交換」の方式で共通鍵を作る。

- Alice は使い捨ての鍵ペアを作り、自分の秘密鍵 × Bob の公開鍵 から共有の秘密を計算する
- Bob は 自分の秘密鍵 × Alice の使い捨て公開鍵 から、同じ共有の秘密を計算できる
- その共有の秘密から共通鍵を作って AES-GCM で暗号化する
(TLS 1.3 や age などのツールは、この考え方を使っている)
"""
import os

from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.hazmat.primitives.kdf.hkdf import HKDF


def derive_key(shared_secret: bytes) -> bytes:
    # 共有の秘密をそのまま鍵にせず、HKDF で AES 用の鍵に整える
    return HKDF(algorithm=hashes.SHA256(), length=32, salt=None, info=b"pubkey-handson").derive(shared_secret)

bob = X25519PrivateKey.generate()
bob_public_key = bob.public_key()

# --- Alice 側 ---
ephemeral = X25519PrivateKey.generate()  # 使い捨ての鍵ペア
alice_shared = ephemeral.exchange(bob_public_key)
nonce = os.urandom(12)
ciphertext = AESGCM(derive_key(alice_shared)).encrypt(nonce, "口座番号は 1234567 です".encode(), None)
# Bob に送るもの: 使い捨ての公開鍵, nonce, 暗号文

# --- Bob 側 ---
bob_shared = bob.exchange(ephemeral.public_key())
plaintext = AESGCM(derive_key(bob_shared)).decrypt(nonce, ciphertext, None)

print("Alice と Bob が計算した共有の秘密は同じか →", "同じ" if alice_shared == bob_shared else "違う")
print("Bob が復号した結果 →", plaintext.decode())
```

```text
Alice と Bob が計算した共有の秘密は同じか → 同じ
Bob が復号した結果 → 口座番号は 1234567 です
```

お互いに相手の秘密鍵を知らなくても、同じ値を計算できるのが鍵交換の仕組みです。TLS 1.3 では、RSA で共通鍵を暗号化して送る方式は廃止され、このような鍵交換の方式が使われています。

## まとめ

動かしてみて分かったことをまとめます。

- 公開鍵は秘密鍵から取り出せるが、逆はできない
- 署名の検証は、メッセージ・署名・鍵のどれか1つでも違えば失敗する
- 署名しても中身は隠れない。隠したいなら暗号化する
- RSA で直接暗号化できるデータは小さい（2048 bit で 190 bytes）。実際にはハイブリッド暗号で、データは AES、共通鍵だけを公開鍵で暗号化する
- Ed25519 は署名専用で暗号化はできない。楕円曲線で暗号化したい場合は、X25519 で鍵交換をしてから AES-GCM を使う

「秘密鍵で署名、公開鍵で検証」という言葉は知っていても、実際に改ざんしたら失敗することや、RSA で暗号化できる大きさに上限があることは、動かしてみて初めて実感できました。

## 参考

https://cryptography.io/en/latest/
