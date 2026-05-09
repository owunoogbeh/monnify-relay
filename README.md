# Monnify Relay (Static IP via Fixie)

A tiny Node.js service that forwards Monnify API calls through Fixie's proxy so they originate from a fixed set of IPs.

## Why this exists
Cloudflare Workers (where the main app runs) don't support outbound HTTP proxies and use a huge dynamic IP pool. Monnify requires IP whitelisting. This relay solves that.

## Architecture
```
Lovable App (Worker)  →  This Relay (Railway)  →  Fixie  →  Monnify
                                                  ↑ 2 static IPs
```

## Deploy to Railway — step by step

### 1. Push this folder to GitHub
- Create a new public repo on github.com (e.g., `monnify-relay`)
- Upload the 3 files in this folder (`index.js`, `package.json`, `README.md`)
  - Easiest way: use github.com's "Add file → Upload files" button

### 2. Deploy on Railway
- Go to https://railway.app → sign up with GitHub (free)
- Click **New Project → Deploy from GitHub repo** → pick the repo you just made
- Railway auto-detects Node.js and deploys (~30 sec)

### 3. Add Fixie
- In your Railway project: **+ New → Database → ...** — actually skip this, Fixie isn't a Railway plugin
- Instead: go to https://usefixie.com → sign up → create a new app
- On Fixie dashboard, copy the **FIXIE_URL** (looks like `http://fixie:longpassword@velodrome.usefixie.com:80`)
- Note the **2 static IPs** Fixie shows you

### 4. Set env vars on Railway
In your Railway service → **Variables** tab, add:
- `FIXIE_URL` = (paste from Fixie)
- `RELAY_SHARED_SECRET` = a long random string you make up (e.g., generate one at https://1password.com/password-generator/) — save this, you'll give it to the Lovable app
- `MONNIFY_BASE_URL` = `https://api.monnify.com` (or sandbox URL if testing)

Railway will redeploy automatically.

### 5. Get your relay URL
- In Railway → **Settings → Networking → Generate Domain**
- You'll get something like `https://monnify-relay-production.up.railway.app`

### 6. Whitelist Fixie's IPs at Monnify
- Log into Monnify dashboard → Settings / Developer / IP Whitelist
- Add the 2 IPs Fixie gave you in step 3

### 7. Tell Lovable
Send back to the Lovable chat:
- **Relay URL** (from step 5)
- **Shared secret** (the one you made up in step 4)

Lovable will store the secret securely and wire the app to use it.

## Test the relay (optional)
```bash
curl https://YOUR-RELAY-URL/health
# → {"ok":true}
```
