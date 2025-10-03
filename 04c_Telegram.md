# Telegram

[Setup at Telegram](#setup-at-telegram) \
[Setup Little-Backup-Box](#setup-little-backup-box) \
[Troubleshooting](#troubleshooting) \
[Formatting](#formatting)

# Setup at Telegram
To publish media from Little-Backup-Box to Telegram, you first need to set up a bot and a group or channel. This is an example setup.

## Open a new chat with "BotFather"
<kbd><img src="images/telegram/01_botfather.jpg" /></kbd>

## Start
<kbd><img src="images/telegram/02_bot_start.jpg" /></kbd>

## Select "/newbot"
<kbd><img src="images/telegram/03_newbot.jpg" /></kbd>

## Choose a nickname for the bot
<kbd><img src="images/telegram/04_newbot_call.jpg" /></kbd>

## Choose a username for the bot
The username must not contain spaces and must end with "_bot".
<kbd><img src="images/telegram/05_newbot_username.jpg" /></kbd>

## Copy the token and keep it secret
Later you will need the token for the setup of the Little-Backup-Box
<kbd><img src="images/telegram/06_newbot_token.jpg" /></kbd>

## Create a new group and add the bot
<kbd><img src="images/telegram/07_new_group_-_add_bot.jpg" /></kbd>

## The bot is now a member of the group
<kbd><img src="images/telegram/08_new_group_-_added_bot.jpg" /></kbd>

## Post a message to the group. This will create a chat ID.
<kbd><img src="images/telegram/09_activate_by_message.jpg" /></kbd>

## Finished!
<kbd><img src="images/telegram/10_activated_by_message.jpg" /></kbd>

# Setup Little-Backup-Box
Now all you have to do is enter your token in the Little-Backup-Box setup and retrieve the chat ID.
In View, you can now mark media for upload and publish it to your group from the backup page.

# Troubleshooting
## Chat does not appear
If the desired chat does not appear (or no longer appears) in the Telegram chat selection list in Little-Backup-Box, simply post "/start" in that chat.

Also check whether your bot's "Group Privacy" is set to off. This is required so that the bot can read messages from the group. This is necessary to obtain the corresponding chat IDs for the groups.

### How to allow your bot to read messages (Group Privacy=off)

#### Go to your chat with “BotFather” and select your bot
<kbd><img src="images/telegram/11_botfather.jpg" /></kbd>

#### Select "Bot settings" and "Group privacy"
<kbd><img src="images/telegram/12_bot_settings.jpg" /></kbd>

#### Turn "Group privacy" off
<kbd><img src="images/telegram/13_group_privacy_off.jpg" /></kbd>

#### Check success
<kbd><img src="images/telegram/14_group_privacy_off_success.jpg" /></kbd>

## Problems sending individual files
Telegram allows you to send files up to 50 MB. Larger files will be rejected and result in an error message. \
The email report provides detailed information about any sending issues.

# Formatting
Little-Backup-Box interprets the file extension when sending text to Telegram:

- **`.txt` files** → send as plain text
- **`.html` files** → send using **HTML parse mode**
- **`.md` files** → send using **MarkdownV2 parse mode**

## Markdown
Supports basic inline formatting:
- `*bold*` → **bold**
- `_italic_` → *italic*
- `` `code` `` (inline)
- ``` ```code block``` ``` (fenced)
- `[link text](https://example.com)`

Line breaks:
- `\n` = new line
- `\n\n` = paragraph

⚠️ Notes:
- No underline or strikethrough support.
- Nested formatting is unreliable → better avoid it.
- Literal `*`, `_`, `` ` ``, `[` should be escaped with `\` if not intended as formatting.


## HTML
Also supported by Telegram, with a minimal tag set:
- `<b>bold</b>` → **bold**
- `<i>italic</i>` → *italic*
- `<u>underline</u>` → underline
- `<s>strikethrough</s>` → ~~strikethrough~~
- `<code>inline code</code>` or `<pre>code block</pre>`
- `<a href="https://example.com">link text</a>`

Line breaks:
- `\n` is ignored
- use `<br>` for line breaks
