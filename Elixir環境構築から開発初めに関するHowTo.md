# Elixir LMS
## Elixirのインストール
* Elixirがインストールされているかの確認

ターミナルにて($は打たなくて良い）<br>
```$ elixir --version```<br>
確認
``` Elixir 1.6.5 (compiled with OTP 19)```

---省略---

## Phenix Web App 起動

```mix phx.new hello```
Phoenixは、ディレクトリ構造とアプリケーションに必要なすべてのファイルを生成し終えたら、
それが私たちに依存関係をインストールしてほしいかどうかを尋ねます。 そのことに「はい」と言ってみましょう。

```$ cd hello```

データベースを作る。

```$  mix ecto.create The database for Hello.Repo has been created ```

サーバーを起動してみる。

``` $ mix phx.server ```

