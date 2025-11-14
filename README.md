# Scroll Meter OAuth Callbacks

This repository hosts the OAuth callback pages for the Scroll Meter iOS app.

## 🔗 Live URLs

Once GitHub Pages is enabled, these pages will be available at:

- **TikTok Callback**: `https://algotrader1.github.io/scrollmeter-oauth/tiktok-callback.html`
- **Instagram Callback**: `https://algotrader1.github.io/scrollmeter-oauth/instagram-callback.html`
- **Generic Callback**: `https://algotrader1.github.io/scrollmeter-oauth/oauth-callback.html`

## 📱 How it works

1. User initiates OAuth login in the Scroll Meter app
2. TikTok/Instagram authentication page opens
3. User authorizes the app
4. TikTok/Instagram redirects to these callback pages
5. JavaScript in the pages automatically opens the Scroll Meter app with the authorization code
6. App completes the authentication flow

## 🔧 Configuration

Use these URLs in your OAuth provider settings:

### TikTok Developer Portal
- Redirect URI: `https://algotrader1.github.io/scrollmeter-oauth/tiktok-callback.html`

### Facebook/Instagram Developer Portal
- Valid OAuth Redirect URI: `https://algotrader1.github.io/scrollmeter-oauth/instagram-callback.html`

## 📄 Files

- `tiktok-callback.html` - TikTok OAuth callback handler
- `instagram-callback.html` - Instagram OAuth callback handler
- `oauth-callback.html` - Generic OAuth callback handler
- `OAUTH_SETUP_INSTRUCTIONS.md` - Complete setup guide

## 🚀 Setup

See [OAUTH_SETUP_INSTRUCTIONS.md](OAUTH_SETUP_INSTRUCTIONS.md) for the complete setup guide.

---

**Note**: This is a public repository required for OAuth callbacks. No sensitive information is stored here.
