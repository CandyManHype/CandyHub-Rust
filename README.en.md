# CandyHub

**Windows x64 · Version 1.0.2** · [Deutsch](README.md)

Install, open and update your apps in CandyHub. The hub is free and starts without a license code.

[**Download CandyHub for Windows**](https://github.com/CandyManHype/CandyHub-Rust/releases/latest/download/CandyHub-Setup.exe)

You only need **CandyHub-Setup.exe**. CandyHub uses the JSON file in the release to verify updates automatically.

![My apps in CandyHub with sample data](images/CandyHub/01-my-apps.png)

## Request access to an app

1. Go to **My apps** and choose **Request access** on the app you want.
2. Enter your name or alias. CandyHub adds your PC ID.
3. Send your request. The hub shows its status and retrieves approval automatically.
4. Once you see **Approved**, install the app directly from the hub.

Each approval covers one app on one PC. Cloudflare processes the request and the operator receives a private Discord notification. You do not need a Discord account. Only share your PC ID and approval details through the request form in the hub.

## Updates and offline use

CandyHub verifies the signed package information before launching setup. Downloads require an internet connection. Approved apps verify the saved approval on your PC at startup. Each approval is checked online once a day, even if you restart the app. If the app stays open, renewal starts up to 15 seconds before the deadline. Offline access lasts up to 24 hours after the last successful check. An earlier expiration date still applies offline. Access ends when the app confirms a suspension or revocation.

![Language and device information in CandyHub settings with sample data](images/CandyHub/02-settings.png)
