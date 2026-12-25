# Header Rack プライバシーポリシー

最終更新日: 2026 年 12 月 25 日

Header Rack（以下「本拡張機能」）は、ユーザーの情報を開発者や第三者のサーバーに送信しません。解析や広告の仕組みもありません。

## 扱う情報

- **入力したヘッダー**（名前・値・メモ）: ブラウザの中（chrome.storage.local）に、暗号化せずに保存します。値には、認証トークンや Cookie など、ユーザーが入力した認証情報が含まれることがあります。
- **送る先のサイトと、ON / OFF の設定**: 同じくブラウザの中に保存します。
- **開いているタブの URL**: 本拡張機能の画面を開いたときに、「サイトを指定」の入力欄にサイト名を入れるために読み取ります。URL の全体や閲覧の履歴は保存しません。

## ヘッダーの送信

ON にしたヘッダーの名前と値は、ユーザーが選んだ送る先へのリクエストに、Chrome が付け加えます。これが本拡張機能の機能です。メモは送りません。

- 「すべてのサイト」を選ぶと（初期設定）、開いたページが読み込む広告・解析・画像などの、ほかの会社のサーバーへのリクエストにも付きます。
- 認証トークンなどの秘密の値を使うときは、「サイトを指定」で送る先を限ってください。
- http:// のサイトへの通信は暗号化されないため、ヘッダーの値も暗号化されずに送られます。

本拡張機能は、ページの内容や通信の内容を読み取りません。

## 第三者への提供

ユーザーの情報を第三者に販売・提供することはありません。上に書いたヘッダーの送信のほかに、情報がユーザーのパソコンの外に出ることはありません。

Chrome の拡張機能の API から受け取る情報の使用は、Chrome ウェブストアのユーザーデータに関するポリシー（限定的使用の要件を含む）に従います。

## 保存した情報の削除

ヘッダーは、画面の × ボタンで 1 つずつ削除できます。本拡張機能をアンインストールすると、保存したすべての情報が削除されます。

## 変更

このポリシーを変更する場合は、このページを更新し、最終更新日を改めます。

## 問い合わせ

https://github.com/kikinodev/header-rack/issues

---

# Header Rack Privacy Policy

Last updated: December 25, 2026

Header Rack ("the extension") does not send any user data to the developer or to any third-party server operated for the developer. It contains no analytics or ads.

## Information the extension handles

- **Headers you enter** (name, value, and note) are stored in your browser (chrome.storage.local) without encryption. Values may include authentication information that you enter, such as access tokens or cookies.
- **The sites to send to and your on/off settings** are stored in your browser in the same way.
- **The URL of the current tab** is read when you open the extension's popup, to fill in the site name when you choose "Specific sites". Full URLs and browsing history are not stored.

## How headers are sent

Chrome adds the names and values of the headers you switch on to requests going to the destinations you choose. This is the purpose of the extension. Notes are never sent.

- With "All sites" (the default), headers are also added to requests that pages make to other companies' servers, such as ads, analytics, and images.
- When you use secret values such as access tokens, choose "Specific sites" to limit where they go.
- Traffic to http:// sites is not encrypted, so header values sent to them are not encrypted either.

The extension does not read the contents of pages or network traffic.

## Sharing

User data is never sold or shared with third parties. Apart from sending headers as described above, no information leaves your computer.

The use of information received from Chrome APIs adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements.

## Deleting your data

You can remove headers one at a time with the × button. Uninstalling the extension deletes everything it stored.

## Changes

If this policy changes, this page will be updated along with the date above.

## Contact

https://github.com/kikinodev/header-rack/issues
