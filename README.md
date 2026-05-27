# OpenClaw with OpenAI Codex OAuth

> Last updated: 27 May 2026

Guide for setting up OpenClaw with ChatGPT Pro / OpenAI Codex OAuth authentication. This lets you run OpenAI models (e.g. `gpt-5.4`) inside OpenClaw agents using your ChatGPT subscription -- no API key needed.

## How It Works

ChatGPT Pro subscription auth uses the `openai-codex` provider in OpenClaw. The flow is PKCE-based OAuth against `auth.openai.com`. No client secret is stored on your machine. Tokens refresh automatically during active use.

## Setup on a Remote VM

### 1. SSH with Port Forwarding

OpenClaw's OAuth callback listens on `localhost:1455`. Forward it so your local browser can complete the flow:

```bash
gcloud compute ssh <vm-name> \
  --zone=<zone> \
  -- -L 1455:127.0.0.1:1455
```

Example for `amit-design-product-claw`:

```bash
gcloud compute ssh amit-design-product-claw \
  --zone=asia-south1-b \
  -- -L 1455:127.0.0.1:1455
```

### 2. Run the OAuth Login

Inside the SSH session:

```bash
openclaw models auth login --provider openai-codex
```

This prints an OAuth URL. Open it in your local browser and log in with your ChatGPT account.

If the callback does not auto-complete, copy the full redirect URL from your browser's address bar:

```
http://localhost:1455/auth/callback?code=...&state=...
```

Paste it back into the SSH terminal.

Do not share callback URLs or OAuth codes. If a code was exposed, start a fresh login.

### 3. Set the Default Model

Check current model:

```bash
openclaw models status --plain
```

List available models from the Codex provider:

```bash
openclaw models list --all --provider openai-codex
```

Set the model:

```bash
openclaw models set openai-codex/gpt-5.4
```

Or combine login and model setting in one step:

```bash
openclaw models auth login --provider openai-codex --set-default
```

### 4. Restart the Gateway

After changing auth or model, restart OpenClaw:

```bash
# If running as a systemd service (recommended)
systemctl --user restart openclaw-gateway.service

# Or via CLI
openclaw gateway restart || openclaw daemon restart
```

### 5. Verify

Run a test agent turn:

```bash
openclaw agent --message "hello, confirm your provider and model"
```

Check model status:

```bash
openclaw models status --plain
```

You should see `openai-codex/gpt-5.4` (or whichever model you set) as the active model with a valid OAuth token.

## Alternative: Wizard Setup

Instead of the direct CLI command, you can use the onboarding wizard:

```bash
openclaw onboard
```

Select `openai-codex` when prompted for your auth choice. Same PKCE flow underneath.

## Notes

- `openai-codex/gpt-5.4` is confirmed working on OpenClaw `2026.3.13`.
- ChatGPT Plus ($20/mo) or ChatGPT Pro ($200/mo) subscription covers Codex usage at a flat rate -- no per-token billing.
- Normal OpenAI API-key auth (`OPENAI_API_KEY`) is separate from ChatGPT Pro subscription auth. This guide covers subscription auth only.
- A `[bedrock-discovery] Failed to list models` warning means stale AWS Bedrock credentials are present. It does not block OpenAI Codex.
- Auth profiles are stored at `~/.openclaw/agents/<agentId>/agent/auth-profiles.json`.
- Token refresh is automatic during active use. Re-auth is only needed if the token is revoked or expires after extended inactivity.

## Troubleshooting

### "Your authentication token has been invalidated"

Re-run the OAuth login flow (steps 1-4 above). The token may have been revoked from the OpenAI dashboard or expired.

### OAuth callback does not complete

Make sure port forwarding is active (`-L 1455:127.0.0.1:1455`). If the browser shows a connection error on `localhost:1455`, the SSH tunnel may have dropped -- reconnect and retry.

### Model shows as available but agent fails

Restart the gateway after auth changes. The running process caches the old token until restarted.
