# How to configure Matrix

When configuring **Little Backup Box → Settings → Social media → Matrix**,
you need to enter:

- **Matrix Homesever**
- **Matrix Username**
- **Matrix Password**

## Wozu Matrix?
Beschreibe kurz, für welche Anwenundungen Matrix optimal ist

## Wenn Du noch keinen Matrix-Account hast
Beschreibe, wie man z.B. auf matrix.org einen Account anlegt und welcher Username sich daraus ergibt

## Konfiguration von LBB
Social media -> Configure Matrix -> Button "Fetch token" öffnet popup Dialog
Eingaben:
Homeserver: z.B. https://matrix.org
Username (Beispiel)
Password
Button "Fetch token"
Button close falls success

Token wird automatisch in das Eingabefeld "Access token of the bot account" übernommen.

Button "Select room" öffnet popup Dialog. Hier werden alle rooms angezeigt, für die Schreibrechte vorliegen. Einen Raum anklicken, ggf. "Send test message" klicken und "Apply". Der Raum wird ebenfalls ins Setup übernommen - Eingabefeld "Matrix room ID". Speichern nicht vergessen.

### Falls keine rooms angezeigt werden
erkläre,wie rooms erstellt werden oder man beitreten kann



# How to configure Matrix

When configuring **Little Backup Box → Settings → Social media → Matrix**, you need to enter:

- **Matrix Homeserver**
- **Matrix Username**
- **Matrix Password**

---

## Why Matrix?
Matrix is ideal for applications where you want real-time messaging, collaboration or social posting in a decentralised, open-protocol environment. According to the official guide, its merits include:
- Full control over your data and homeserver choice
- Federation across servers: you can communicate with users on other homeservers.
- Support for end-to-end encryption, group chats, rooms/spaces, bridging to other services.
Hence if you want to post backups, notifications or social messages to a room you control (rather than a central platform), Matrix is a very good choice.

---

## If you don’t yet have a Matrix account
You can use a public homeserver such as Matrix.org Foundation’s server ([[https://matrix.org]]) to create your first account.
Steps:
1. Visit a Matrix client or the registration page (for example via Element) on the homeserver of your choice.
2. Choose the homeserver (e.g. `matrix.org`) and click “Create account” or “Register”.
3. Enter your desired username (local‐part) and password. For example: if you choose username `alice` on `matrix.org`, your Matrix ID (MXID) will be `@alice:matrix.org`.
4. (Optional) Provide an email address and verify it if required by the homeserver.
5. Once registered, you can login and start using rooms or join existing rooms.

---

## Configuring Little Backup Box
**Settings → Social media → Configure Matrix**
1. Click the button **“Fetch token”** → a popup dialog appears.
2. Fill in:
   - Homeserver: e.g. `https://matrix.org`
   - Username: your full MXID username (e.g. `@alice:matrix.org`)
   - Password: the password you set when registering your account
3. Click **“Fetch token”**.
4. If successful, the dialog shows success and you click **Apply**. The Access Token is automatically filled into the field **“Access token of the bot account”**.
5. Click **“Select room”** → another popup dialog appears listing all rooms for which the bot account has write permissions.
6. Click the room you wish to use. (Optionally click **“Send test message”** to verify.)
7. Click **“Apply”**, and the room is selected and its Room ID is inserted into the field **“Matrix room ID”**.
8. Don’t forget to **Save** your Little Backup Box settings.

### If no rooms are displayed
If the room list is empty, it means your bot account has no rooms it can write to yet. To resolve:
- Join or create a room in your Matrix client using your account.
- Ensure the account you used for the token has permission to send messages in that room (or set it as admin/moderator).
- If needed, create a new room: in your Matrix client create a “New room”, name it, set write permissions for your bot account.
- After the room exists and the bot account is joined with send rights, retry **“Select room”** in Little Backup Box — the room should then appear.

