---
title: 接続ファイルを使って Jupyter のカーネルから計算結果を救出したメモ
tags:
  - Jupyter
  - Python
  - VSCode
  - SSH
  - tips
private: false
updated_at: '2026-11-29T19:09:34+09:00'
id: 21a4ab39d9d132fb7ac9
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

VS Code からサーバーに SSH 接続して、ノートブックで長い計算を実行していました。その途中で接続元の PC が落ちたので、VS Code を開き直しました。ところが、ノートブックには新しい空のカーネルがつながっていて、それまでに計算していた途中の内容が見られなくなっていました。

ただ、サーバー側を見ると元のカーネルはまだ動いていました。そこで、カーネルの接続ファイルを使って外から元のカーネルに接続し、計算結果をファイルに保存して救出しました。

この件をきっかけに、普段何気なく使っていたノートブックがどういう仕組みで動いているのかを調べてみました。この記事では、まず Jupyter の「カーネル」とは何かを整理し、そのうえで救出の手順と、試して分かった注意点をまとめます。

### 環境

- Python 3.12
- jupyter_client 8.9.1 / ipykernel 7.3.0
- VS Code 1.132（Jupyter 拡張、SSH でサーバーに接続）

## Jupyter のカーネルとは

Jupyter のノートブック環境では、画面の表示や操作を担当するフロントエンドと、コードの実行を担当するカーネルが分かれています。

| | 役割 | 例 |
|---|---|---|
| フロントエンド | セルの表示・入力、結果の表示 | VS Code のノートブック画面、JupyterLab |
| カーネル | コードを実際に実行し、変数を保持する | `ipykernel` の Python プロセス |

大事なのは、カーネルがフロントエンドとは独立したプロセスとして動き、変数や計算結果を自身のメモリ上に保持しているという点です。そのため、フロントエンドが落ちても、カーネルは動き続けることがあります。

セルを実行すると、フロントエンドはカーネルに「このコードを実行して」と頼み、カーネルは実行結果や出力を送り返します。この行き来には役割ごとに別々の経路（チャネル）があり、この記事に関係するのは次の2つです。

- shell: コードの実行を頼み、その返事を受け取る
- iopub: 出力や進捗が流れてくる。接続している全員に届く

カーネルの起動時には、カーネルへの接続に必要な情報を記録した接続ファイルが用意されます。保存場所は環境によって異なり、次のコマンドで確認できます（私の環境では `~/.local/share/jupyter/runtime/` でした）。

```bash
jupyter --runtime-dir
```

ファイル名は `kernel-*.json` で、中身は次のような JSON です。

```json
{
  "shell_port": 50001,
  "iopub_port": 50002,
  "stdin_port": 50003,
  "control_port": 50004,
  "hb_port": 50005,
  "ip": "127.0.0.1",
  "key": "xxxxxxxx-xxxxxxxx...",
  "transport": "tcp",
  "signature_scheme": "hmac-sha256",
  "kernel_name": "python3"
}
```

各項目の意味は次のとおりです。

| 項目 | 意味 |
|---|---|
| `shell_port` / `iopub_port` / `stdin_port` / `control_port` | 各チャネルの通信に使うポート番号。この記事で使うのは shell と iopub |
| `hb_port` | 生存確認（heartbeat）用のポート番号 |
| `ip` | カーネルが待ち受けているアドレス。`127.0.0.1` なら同じマシンからだけ接続できる |
| `transport` | 通信方式。通常は `tcp` |
| `key` | メッセージに付ける署名の鍵。これを知らないクライアントのメッセージは、カーネルに受け付けられない |
| `signature_scheme` | 署名の計算方式 |
| `kernel_name` | カーネルの種類の名前。空のこともある |

つまり、「どこに」「どのような通信方式で」接続し、「どのようにメッセージに署名するか」が書かれたファイルです。このファイルがあれば、元のフロントエンドでなくても同じカーネルに接続できます。複数のクライアントが同時に接続することもできます。

### メッセージの中身

フロントエンドとカーネルがやり取りするデータは「メッセージ」と呼ばれ、Python から受け取ると辞書になっています。この記事で使うのは次の項目です。

| 項目 | 意味 |
|---|---|
| `msg_type` | メッセージの種類（下の表） |
| `content` | 中身。種類によって入っているものが違う |
| `parent_header` | どのリクエストへの応答か。中の `msg_id` が、元のリクエストの ID と一致する |

iopub に流れてくる主な `msg_type` は次のとおりです。

| `msg_type` | 中身 |
|---|---|
| `stream` | `print()` などのテキスト出力 |
| `error` | 例外が起きたときのエラー内容 |
| `status` | カーネルの状態。`busy`（実行中）か `idle`（待機中） |
| `comm_msg` | 進捗バーなどのウィジェット（ノートブック上に表示される部品）の更新 |

## 救出の手順

### 1. 元のカーネルが生きているか確認する

カーネルは `ipykernel_launcher` という名前の Python プロセスとして動いているので、`ps` で探します。

```bash
ps aux | grep ipykernel_launcher | grep -v grep
```

```text
root  5984 92.1 22.7 ... python -m ipykernel_launcher --f=/root/.local/share/jupyter/runtime/kernel-v3eb05....json
root 13951  0.7  0.4 ... python -m ipykernel_launcher --f=/root/.local/share/jupyter/runtime/kernel-v37c76....json
```

2列目が PID（プロセスの番号）、3列目と4列目が CPU とメモリの使用率です。私のときは2つありました。

- 起動時刻が古く、CPU 使用率が高い方（PID 5984）が、計算を続けている元のカーネル
- 新しい方（PID 13951）が、VS Code が再接続したときに立ち上げた空のカーネル

コマンドラインの `--f=` の後ろが、そのカーネルの接続ファイルです。

### 2. 接続して進捗を覗く

`jupyter_client` は、Python からカーネルに接続するための Jupyter 公式のライブラリです。これで接続し、iopub チャネルに流れてくるメッセージを受信します。iopub は接続中の全クライアントに配信されるので、後から接続したクライアントでも、実行中のセルの出力を受け取れます。

```python
import time
from queue import Empty

import jupyter_client

CF = "/root/.local/share/jupyter/runtime/kernel-v3eb05....json"

# BlockingKernelClient は、受信するまで待つ（同期的に動く）クライアント
kc = jupyter_client.BlockingKernelClient(connection_file=CF)
kc.load_connection_file()  # 接続ファイルからポートと鍵を読み込む
kc.start_channels()  # 各チャネルに接続する
# kc.wait_for_ready() は呼ばない（理由は後述）

# 15秒間、iopub に流れてくるメッセージを受信する
end = time.time() + 15
while time.time() < end:
    try:
        msg = kc.get_iopub_msg(timeout=2)
    except Empty:  # 2秒間何も届かなければ、もう一度待つ
        continue
    if msg["msg_type"] == "comm_msg":  # ウィジェットの更新だけを見る
        state = msg["content"].get("data", {}).get("state", {})
        if "value" in state:
            print(state["value"])
```

`tqdm.auto` は、実行環境に応じて進捗バーの表示方法を切り替えます。今回の環境では、進捗バーがウィジェットとして表示されていました。そのため、進捗に関する情報は `stream` ではなく `comm_msg` として届き、`state` の `value` に次のような進捗バーの文字列が入っていました。ウィジェットの種類によっては、`value` に数値が入るメッセージも混ざります。

```text
 3120/10000 [10:24<22:56,  5.00it/s]
```

これで、元のカーネルがまだ計算中であることと、残りの時間が分かりました。

### 3. 割り込んでから、保存するコードを送る

残り時間が長かったので、計算を止めて、それまでの結果を保存することにしました。手順2で接続したクライアント `kc` を、そのまま使います。

```python
import os
import signal

PID = 5984

os.kill(PID, signal.SIGINT)  # 実行中のセルを割り込みで止める
time.sleep(5)  # 割り込みが効くのを待つ（後述）

msg_id = kc.execute("df.to_pickle('results.pkl')\nprint('saved')")
while True:
    msg = kc.get_iopub_msg(timeout=30)
    if msg["parent_header"].get("msg_id") != msg_id:
        continue
    if msg["msg_type"] == "stream":
        print(msg["content"]["text"], end="")
    elif msg["msg_type"] == "error":
        print(msg["content"]["ename"], msg["content"]["evalue"])
    elif msg["msg_type"] == "status" and msg["content"]["execution_state"] == "idle":
        break

kc.stop_channels()
```

SIGINT は、ターミナルで Ctrl+C を押したときなどに送られる信号（シグナル）です。Python では通常、SIGINT を受け取ると `KeyboardInterrupt` という例外が発生します。これを利用して、カーネル自体は終了させずに、実行中のコードだけを止めます。カーネルのプロセスは生きているので、変数はメモリに残ったままです。そこへ `execute` で保存用のコードを送れば、計算結果をファイルに書き出せます。

ただし、救出できるのは、割り込んだ時点でカーネルのメモリ上に残っていて、Python のコードから参照できるデータだけです。たとえば次の2つでは結果が変わります。

```python
# 途中までの results を救出できる（1件ごとに append しているため）
results = []
for i in range(10000):
    results.append(process(i))

# 救出できない（リストが完成するまで results に代入されないため）
results = [process(i) for i in range(10000)]
```

なお、`execute` はコードの実行を頼むメソッドで、そのリクエストの `msg_id` を返します。iopub には他のリクエストへの応答も流れてくるので、`parent_header` の `msg_id` が一致するものだけを拾います。`status` が `idle` になったら、そのコードの実行は終わっています。

## 試して分かった注意点

### 処理中のカーネルには `wait_for_ready()` がタイムアウトする

`jupyter_client` のサンプルでは、接続直後に `kc.wait_for_ready()` を呼ぶことが多いです。しかしこれは、shell チャネルに `kernel_info`（カーネルの情報を問い合わせるリクエスト）を送って、返事を待つ処理です。カーネルが長いセルを実行中だと返事ができないので、次のエラーになります。

```text
RuntimeError: Kernel didn't respond in 30 seconds
```

処理中のカーネルに接続するときは、`wait_for_ready()` を呼ばずに iopub を受信するだけにします。

### 割り込みの前に送った `execute` は破棄されることがある

「処理中のカーネルにリクエストを送っておけば、今のセルが終わった後に順番に実行される」というのは正しい挙動です。ところが、割り込み（SIGINT）で今のセルをエラー終了させると、その時点で待ち行列にあったリクエストが破棄されることがあります（返事の `status` が、打ち切られたことを示す `aborted` になる）。

これは `execute` の `stop_on_error` という引数（既定値は `True`）によるものです。ipykernel は、`stop_on_error=True` で送られたセルがエラーで終わると、待ち行列にある後続のリクエストを打ち切ります。ここで効くのは、後から送った保存用のリクエストではなく、エラーで終わった側、つまり割り込まれた長いセルの設定です。ノートブックの画面からセルを実行したときにこの値がどう送られているかはフロントエンドの実装によるので、救出する側では打ち切られる前提で考えるのが安全です。

再現で確かめた結果は次のとおりです。

| 長いセルの `stop_on_error` | 保存用のコードを送ったタイミング | 結果 |
|---|---|---|
| `True`（既定値） | SIGINT の前 | `aborted`（実行されない） |
| `True`（既定値） | SIGINT の数秒後 | `ok`（計算結果を保存できた） |
| `False` | SIGINT の前 | `ok`（計算結果を保存できた） |

救出する側からは長いセルの設定を変えられないので、保存用のコードは、割り込みが効いてカーネルが idle に戻ってから送ります。上の手順で `time.sleep(5)` を入れているのはこのためです。ただし、5秒で idle に戻ることが保証されるわけではありません。確実にするなら、iopub で `execution_state` が `idle` になったのを確認してから送ります。

### カーネルはいつまでも生きているとは限らない

私のときは、途中までの計算結果を保存した直後、続けて送った処理の途中で元のカーネルが落ちました。原因ははっきりしていません。メモリ不足で強制終了されたか、VS Code が再接続した際に古いカーネルを片付けたのかもしれません。

救出できると分かったら、まず保存を最優先にするのが安全です。

## もっと手軽な方法

対話的に操作するだけなら、`jupyter console` でも既存のカーネルに接続できます。

```bash
jupyter console --existing /root/.local/share/jupyter/runtime/kernel-v3eb05....json
```

ただし、処理中のカーネルではプロンプトがすぐに返ってこないことがあります。進捗を見たり、割り込みと保存のタイミングを制御したりするなら、上のように `jupyter_client` で書く方が確実です。

## 注意

接続ファイルには、カーネルにコードを実行させるための鍵が含まれています。このファイルを読める人は、そのカーネル上で任意のコードを実行できます。共有サーバーでは、ファイルの権限に注意してください。

## まとめ

- Jupyter はフロントエンドとカーネルに分かれていて、変数はカーネルのプロセスにある
- フロントエンドが落ちても、カーネルは生きていることがある
- 接続ファイルがあれば、`jupyter_client` で外から接続し、進捗の確認、割り込み、計算結果の保存ができる
- 処理中のカーネルに対しては `wait_for_ready()` を呼ばない。保存のコードは割り込みが効いてから送る
