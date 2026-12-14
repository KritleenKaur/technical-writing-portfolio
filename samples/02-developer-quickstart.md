# Quickstart: Integrate OAuth 2.0 SSO in 10 Minutes

This quickstart guide walks you through adding Single Sign-On (SSO) authentication to a Node.js web application using OAuth 2.0 and OpenID Connect (OIDC).

## Prerequisites

Before you begin, ensure you have the following:
* **Node.js 18+** and **npm** installed on your local machine
* An active developer tenant account (free at `https://example-identity.com`)
* Your application's **Client ID**, **Client Secret**, and **Issuer URL** from the admin dashboard

---

## Step 1: Register Your Application

1. Sign in to the **Admin Console** at `https://example-identity.com`.
2. Navigate to **Applications** > **Create App Integration**.
3. Select **OIDC - OpenID Connect** as the sign-in method and **Web Application** as the application type.
4. Enter the following redirect URIs:
   * **Sign-in redirect URI:** `http://localhost:3000/callback`
   * **Sign-out redirect URI:** `http://localhost:3000`
5. Click **Save** and copy your **Client ID** and **Client Secret**.

---

## Step 2: Set Up Your Project

Create a new project directory, initialize npm, and install the required dependencies.

```bash
mkdir sso-quickstart && cd sso-quickstart
npm init -y
npm install express express-openid-connect dotenv
```

Create a `.env` file in the root of your project and add your credentials:

```env
ISSUER_BASE_URL=https://example-identity.com
CLIENT_ID=your_client_id_here
CLIENT_SECRET=your_client_secret_here
BASE_URL=http://localhost:3000
SESSION_SECRET=a_long_random_string_at_least_32_characters
```

> **Security Note:** Never commit your `.env` file or `CLIENT_SECRET` to version control. Add `.env` to your `.gitignore` file.

---

## Step 3: Configure Authentication Middleware

Create an `index.js` file and add the following code to configure OIDC login, logout, and protected routes:

```javascript
require('dotenv').config();
const express = require('express');
const { auth, requiresAuth } = require('express-openid-connect');

const app = express();

const config = {
  authRequired: false,
  auth0Logout: true,
  secret: process.env.SESSION_SECRET,
  baseURL: process.env.BASE_URL,
  clientID: process.env.CLIENT_ID,
  issuerBaseURL: process.env.ISSUER_BASE_URL,
};

// Attaches /login, /logout, and /callback routes automatically
app.use(auth(config));

// Public home route
app.get('/', (req, res) => {
  res.send(req.oidc.isAuthenticated() ? 'Logged in' : 'Logged out');
});

// Protected profile route
app.get('/profile', requiresAuth(), (req, res) => {
  res.json(req.oidc.user);
});

app.listen(3000, () => {
  console.log('Server running at http://localhost:3000');
});
```

---

## Step 4: Run and Verify the Integration

1. Start your local server:
   ```bash
   node index.js
   ```
2. Open your browser and visit `http://localhost:3000`. You should see `Logged out`.
3. Navigate to `http://localhost:3000/login` to trigger the SSO sign-in flow.
4. Sign in with your test user credentials. You will be redirected back to `http://localhost:3000`, which now displays `Logged in`.
5. Visit `http://localhost:3000/profile` to confirm your application receives the user's JSON identity claims (`sub`, `name`, and `email`).

---

## Troubleshooting

| Symptom | Cause | Solution |
| :--- | :--- | :--- |
| `invalid_redirect_uri` error on login | The callback URL in `.env` does not match the Admin Console | Ensure `http://localhost:3000/callback` is listed under **Sign-in redirect URIs** |
| `401 Unauthorized` on token exchange | Incorrect `CLIENT_SECRET` or expired secret | Regenerate the Client Secret in the Admin Console and update `.env` |
| Infinite redirect loop | `SESSION_SECRET` is missing or cookies are blocked over HTTP | Verify `SESSION_SECRET` is at least 32 characters and test in an incognito window |

---

## Next Steps

* [User Authentication and Token API Reference](./01-rest-api-reference.md)
* [How to Fix Multi-Factor Authentication (MFA) Push Notification Delays](./08-knowledge-base-article.md)
