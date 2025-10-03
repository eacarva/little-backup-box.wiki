# Configuring Bluesky API Access

To connect an application to **Bluesky**, you need three configuration values:

- **API_BASE_URL**
- **IDENTIFIER**
- **APP_PASSWORD**

## 1. API_BASE_URL
The base URL of the Bluesky API.
Use the official endpoint: https://bsky.social

## 2. IDENTIFIER
Your Bluesky **identifier** is either:
- Your account email address, or
- Your handle (e.g. `@username.bsky.social`)

**Example:**
Your mail address
or
@yourname.bsky.social

## 3. APP_PASSWORD
For security reasons, you should not use your main account password.
Instead, create a dedicated **App Password**:

1. Log in to [Bluesky Settings](https://bsky.app/settings/app-passwords).
2. Open **Privacy and security**
2. Open **App Passwords**.
3. Click **+ Add App Password**.
4. Give it a descriptive name (e.g. Little-Backup-Box).
5. Copy the generated password – you will not be able to see it again later.

**Example format:**
abcd-efgh-ijkl-mnop

## Notes
- Keep your **App Password** secret.
- You can revoke App Passwords at any time in your Bluesky account settings.
- If you lose it, simply create a new one.
