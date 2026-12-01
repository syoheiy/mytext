# MyText（ウェブ版）

好みのキーアサインでテキストを入力し、共有で Google Keep などへ送るための入力フロントエンドです。
入力した内容はブラウザの中（localStorage）にだけ保存され、サーバーへは送信されません。

## 使い方

- タイトルと本文を入力し、「送る」から共有先（Keep など）を選ぶ
- 下書きは自動保存され、次に開いたときに続きが残る
- スマートフォンのブラウザで開き、「ホーム画面に追加」するとアプリのように使える（PWA）

## キーアサイン（物理キーボード向け）

| キー | 動作 |
|---|---|
| Ctrl+D / Ctrl+S | 右 / 左へ1文字 |
| Ctrl+E / Ctrl+X | 上 / 下へ1行（論理行） |
| Ctrl+K / Ctrl+O | 行頭 / 行末 |
| Ctrl+↑ / Ctrl+↓ | 文頭 / 文末 |
| Ctrl+H | Backspace |
| Ctrl+M | 改行 |
| Ctrl+A / Ctrl+C / Ctrl+V | 全選択 / コピー / 貼り付け |
| Ctrl⇔Caps 入れ替え（試行） | Caps Lockを押している間はCtrlとして扱い、CtrlキーはCaps Lock（トグル）として扱う。画面上のスイッチで無効化できる |

## GitHub Pages での公開手順

1. GitHub で新しいリポジトリを作成する（Public）
2. このフォルダの中身（`index.html`、`manifest.webmanifest`、`sw.js`、`icons/` フォルダ、`README.md`）をリポジトリのルートにアップロードする
3. リポジトリの Settings → Pages で、Source を「Deploy from a branch」、Branch を「main / (root)」にして Save
4. 数分で `https://<ユーザー名>.github.io/<リポジトリ名>/` で HTTPS 配信される

HTTPS で配信されるため、PWA として「ホーム画面に追加」してオフラインでも使えます。

## 注意

- Ctrl と Caps Lock の入れ替えは試行機能です。OS 側の Caps Lock 状態までは制御できないため、環境によっては期待どおりに動かない場合があります。その場合は画面上のスイッチで無効化してください。
- 上下移動は論理行（改行単位）です。折り返し表示の行ではありません。
