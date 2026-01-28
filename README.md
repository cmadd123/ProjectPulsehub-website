# ProjectPulse Website

Minimal static website for deep linking and app verification.

## Files

- **index.html** - Main landing page
- **join.html** - Client invitation landing page (handles `/join/{projectId}` routes)
- **.well-known/assetlinks.json** - Android App Links verification
- **.well-known/apple-app-site-association** - iOS Universal Links verification

## Setup Instructions

### 1. Get SHA-256 Fingerprint (Android) ✅ DONE

**Debug fingerprint already added:**
```
21:F1:ED:CB:C8:A6:43:95:D8:B1:F2:62:29:B1:C7:87:33:1A:A4:0A:B1:B3:D5:B1:45:59:6E:7D:ED:E2:15:F5
```

**For production release keystore (later):**
```bash
cd C:\Users\Administrator\Downloads\conscious_apps\projectpulse\android
keytool -list -v -keystore app\upload-keystore.jks -alias upload
```
Add production fingerprint to `assetlinks.json` alongside debug fingerprint.

### 2. Get Team ID (iOS)

1. Go to Apple Developer Account
2. Find your Team ID (10 characters)
3. Update `.well-known/apple-app-site-association` with `TEAM_ID.com.projectpulse.app`

### 3. Deploy to GitHub Pages

```bash
cd C:\Users\Administrator\Downloads\conscious_apps
git init projectpulse-website
cd projectpulse-website
git add .
git commit -m "Initial website for deep linking"
git remote add origin https://github.com/YOUR_USERNAME/projectpulse-website.git
git push -u origin main
```

Then in GitHub repo settings:
- Go to Settings → Pages
- Source: Deploy from main branch
- Save

### 4. Point Domain to GitHub Pages

In your domain registrar (Namecheap, GoDaddy, etc.):

**Add these DNS records:**

```
Type: CNAME
Host: www
Value: YOUR_USERNAME.github.io

Type: A
Host: @
Value: 185.199.108.153

Type: A
Host: @
Value: 185.199.109.153

Type: A
Host: @
Value: 185.199.110.153

Type: A
Host: @
Value: 185.199.111.153
```

**Configure custom domain in GitHub:**
- Settings → Pages → Custom domain
- Enter: `projectpulsehub.com`
- Enable "Enforce HTTPS"

## Testing Deep Links

**Android:**
```
adb shell am start -a android.intent.action.VIEW -d "https://projectpulsehub.com/join/test123"
```

**iOS:**
Test in Safari by navigating to:
```
https://projectpulsehub.com/join/test123
```

## File Serving Notes

- `.well-known` files must be served with MIME type `application/json`
- `apple-app-site-association` has NO file extension (correct)
- Both verification files must be accessible via HTTPS
- GitHub Pages automatically handles HTTPS with Let's Encrypt
