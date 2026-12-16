# Leaf by Leaf

Leaf by Leaf (매일열장) is a reading habit app for iOS and Android. Each day you log the pages you read and one sentence that stayed with you. This plugin lets Claude keep that log with you.

## What you can do

- **Log today's reading.** Say "I read Demian up to page 84 today" and the sentence you want to keep. Claude saves the record under your name.
- **See where you are.** Ask whether you logged today, how long your streak is, and which books you are reading.
- **Move an old reading log in.** Give Claude a spreadsheet or notes with dates. Claude shows how many records would be created, skipped or rejected before anything is saved.
- **Undo.** Claude can delete records that were written or imported through a connection. Records you wrote in the app are never deleted by Claude.

## What is in the plugin

- The Leaf by Leaf connector, a remote MCP server at `https://maeil-api.swyang.dev/mcp`
- Two skills: `log-reading` for daily records and `import-reading-log` for moving older records in

## Before you connect

You need a Leaf by Leaf account, made in the app from the App Store or Google Play.

When you connect, an approval page shows an 8-character code. Open the app, go to Settings → Bot connection → Approve a connection, and enter the code. It is valid for 30 minutes. You never type a password into Claude, and you can end the connection on the same screen at any time.

## What the connector can access

Only your own account: your reading records (date, book, pages, your sentence and note), your shelf and your streak. It does not receive your nickname, your email or other people's data.

## Links

- Connection guide: https://maeil.swyang.dev/en/bot-guide/
- Privacy policy: https://maeil.swyang.dev/en/privacy/
- Support: korteamjurassic@gmail.com
