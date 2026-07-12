# Discord Invite Redirect

Technical Art ServerのDiscord招待ページへ転送するGitHub Pagesサイトです。

SNS本文に含まれる `discord.gg/...` をスクレイピングで直接収集するスパムBotへの軽い対策として、GitHub Pagesを経由します（ただし、PublicリポジトリとGitHub Pagesから招待URLを確認できるため、本格的なBot対策や招待URLを隠す仕組みではないです）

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
