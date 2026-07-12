# Discord Invite Redirect

Technical Art ServerのDiscord招待ページへ転送するGitHub Pagesサイトです。

SNS本文にDiscord招待URLを直接掲載せず、単純な直接収集を減らすための軽い緩衝材として使用します。PublicリポジトリとGitHub Pagesから招待URLを確認できるため、招待URLを隠す仕組みやBot対策としては扱いません。

## 招待リンクの更新

Discordで新しい招待リンクを発行した後、`index.html` の次の2か所を同じURLへ変更します。

- 手動リンクの `href`
- `DISCORD_INVITE_URL`

GitHub Pagesへの反映と新しい招待リンクの動作を確認してから、古い招待リンクを削除します。

## GitHub Pagesの設定

リポジトリの `Settings` > `Pages` を開き、次の内容を設定します。

- `Source`: `Deploy from a branch`
- `Branch`: `main`
- `Folder`: `/ (root)`

公開URLは通常、次のURLです。

`https://technical-art-server.github.io/discord-invite-redirect/`
