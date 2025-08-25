[README.md](https://github.com/user-attachments/files/21966700/README.md)
# Dark Side – TikTok OAuth Test (GitHub Pages)

This repository hosts simple static pages for TikTok Developer integration:

- `privacy.html` – Privacy Policy
- `tos.html` – Terms of Service
- `callback.html` – OAuth redirect target (shows the `code` query parameter)

## How to enable GitHub Pages

1. Push these files to a **public** repository on GitHub, e.g. `darkside-app`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select **Branch: `main`** and **Folder: `/ (root)`**, then **Save**.
5. The site will be available at: `https://<your-username>.github.io/darkside-app/`

Useful URLs for TikTok Developer Console:
- Privacy Policy URL: `https://<your-username>.github.io/darkside-app/privacy.html`
- Terms of Service URL: `https://<your-username>.github.io/darkside-app/tos.html`
- Redirect URI: `https://<your-username>.github.io/darkside-app/callback.html`

## OAuth authorize URL example

Replace `CLIENT_KEY` and `<your-username>` with your values:

```
https://www.tiktok.com/auth/authorize/?client_key=CLIENT_KEY&scope=user.info.basic,video.list&response_type=code&redirect_uri=https%3A%2F%2F<your-username>.github.io%2Fdarkside-app%2Fcallback.html&state=xyz
```

When TikTok redirects back to the `callback.html`, it will include `?code=...&state=...` in the URL. Use that `code` to exchange for an access token.
