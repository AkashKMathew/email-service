# Email API Service (Nodemailer + Netlify Functions)

A tiny serverless API that sends an email via Gmail/Nodemailer.

## 1. Get a Gmail App Password

Regular Gmail passwords won't work with Nodemailer; you need an **App Password**.

1. Turn on 2-Step Verification on the Gmail account: https://myaccount.google.com/security
2. Go to https://myaccount.google.com/apppasswords
3. Create a new app password (name it anything, e.g. "Netlify Email API")
4. Copy the 16-character password — you'll use it as `GMAIL_APP_PASSWORD`

## 2. Project structure

```
email-api-service/
├── netlify/
│   └── functions/
│       └── send-email.js   # the API logic
├── netlify.toml             # netlify config + /api alias
├── package.json
├── .env.example
└── .gitignore
```

## 3. Local setup

```bash
cd email-api-service
npm install
cp .env.example .env   # then fill in GMAIL_USER and GMAIL_APP_PASSWORD
npx netlify dev
```

This runs the function locally, by default at:
`http://localhost:8888/.netlify/functions/send-email`
(or `http://localhost:8888/api/send-email` via the redirect alias)

## 4. Deploy to Netlify

**Option A — via Git (recommended)**
1. Push this folder to a GitHub/GitLab/Bitbucket repo
2. In Netlify: **Add new site → Import an existing project**, pick the repo
3. Build settings: leave build command empty, no publish directory needed (it's just functions) — Netlify will detect `netlify.toml` automatically
4. Go to **Site settings → Environment variables** and add:
   - `GMAIL_USER` = your Gmail address
   - `GMAIL_APP_PASSWORD` = the app password from step 1
5. Deploy

**Option B — via Netlify CLI**
```bash
npm install -g netlify-cli
netlify login
netlify init
netlify env:set GMAIL_USER your-email@gmail.com
netlify env:set GMAIL_APP_PASSWORD your-app-password
netlify deploy --prod
```

Your live endpoint will be:
```
https://YOUR-SITE-NAME.netlify.app/api/send-email
```
(or `https://YOUR-SITE-NAME.netlify.app/.netlify/functions/send-email`)

## 5. Calling it from your React + Node app (on Render)

This is a plain HTTPS POST endpoint, so it can be called from your React
frontend directly, or from your Node backend if you'd rather keep the
Netlify URL server-side. Example from React:

```js
async function sendEmail() {
  const response = await fetch('https://YOUR-SITE-NAME.netlify.app/api/send-email', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      to: 'recipient@example.com',
      subject: 'Hello from my app',
      html: '<h1>Hi there!</h1><p>This is a test email.</p>',
    }),
  });

  const data = await response.json();
  console.log(data); // { success: true, message: 'Email sent successfully.', id: '...' }
}
```

### Request body

| Field     | Type   | Required | Description                  |
|-----------|--------|----------|-------------------------------|
| `to`      | string | yes      | Recipient email address       |
| `subject` | string | yes      | Email subject line            |
| `html`    | string | yes      | HTML content of the email     |

### Response

Success (`200`):
```json
{ "success": true, "message": "Email sent successfully.", "id": "<message-id>" }
```

Error (`400` / `500`):
```json
{ "success": false, "error": "description of what went wrong" }
```

## A note on security

Add:

- An API key check (a shared secret in a request header, validated in the function)
- Restricting `Access-Control-Allow-Origin` in `send-email.js` to your Render
  app's exact domain instead of `*`
- Basic rate limiting (e.g. via a Netlify Edge Function or a third-party service)
