# Jesus Film Project - Email Verification

This GitHub Pages site hosts the Android App Links verification for the Jesus Film Project Android app.

## Contents

- `/.well-known/assetlinks.json` - Digital Asset Links file for Android App Links
- `/users/verify/` - Email verification endpoint

## Usage

### Android App Links Verification

The assetlinks.json file authorizes the Jesus Film app to handle deep links from this domain.

**Debug App:**
- Package: `com.jesusfilmmedia.android.jesusfilm.debug`
- Certificate: SHA-256 fingerprint included

### Email Verification Flow

When users receive verification emails, clicking the link will:
1. Open this domain at `/users/verify/?token=XXX&email=XXX`
2. The page attempts to open the Android app via intent
3. The app handles the verification via deep link

## Deployment

This site is automatically deployed via GitHub Pages from the `main` branch.

## Testing

Test the App Links with:
```bash
adb shell am start -W -a android.intent.action.VIEW \
  -d "https://up-tandem.github.io/jfp/users/verify?token=123&email=test@example.com" \
  com.jesusfilmmedia.android.jesusfilm.debug
```
