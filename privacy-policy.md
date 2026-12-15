# Focus Filter Suite: Privacy Policy

Last updated: 15 December 2026

Focus Filter Suite is a browser extension that blocks and limits distracting websites using rules the user writes. This policy says what data it handles. In short: **the developer receives no data.** The extension has no developer server, no analytics, no advertising and no tracking.

## What stays on your device
The extension stores the following in your browser's extension storage:
- your rules, delay settings, goals and pending changes;
- time-spent counts and block-screen counts for the sites you chose to watch, used for limits, the Today view and the weekly report (kept up to 400 days);
- answers you type on "what are you here to do?" screens;
- settings such as an optional partner-lock code (stored only as a salted hash).

If your browser sync is turned on, the browser may copy your rules and settings between your own devices through the browser vendor's sync service. The developer cannot see that data.

## What is sent off your device, and only if you turn it on
Each of these features is off until you set it up yourself.

1. **AI check (optional).** If you add an Anthropic API key, the extension sends the title, URL path, a short text excerpt of the page, and video or post titles and channel names to Anthropic's API (api.anthropic.com), using your own key, to decide whether the page is on or off topic. See Anthropic's privacy policy for how it handles that data. If you point the extension at a local model on your own computer instead, the data goes only to that address.
2. **Rule sync through GitHub (optional).** If you add a GitHub token, your rules are saved to a secret gist in your own GitHub account (api.github.com) so your devices can share them. Your token is used only to talk to GitHub.
3. **Accountability messages (optional).** If you enter a notification address (for example an ntfy.sh topic or a webhook), the extension sends short messages to it, such as a rule change you queued with your reason, block-screen counts and a weekly summary. They go only to the address you chose.
4. **Clock check.** To stop clock changes from being used to dodge delays, the extension occasionally makes a plain request to a public connectivity-check address (detectportal.firefox.com or google.com) and reads the time from the response. No personal data is sent beyond what any web request contains, such as your IP address.
5. **Companion app on Android (optional).** On Firefox for Android, if you enter a pairing token, the extension talks to the Focus Filter Suite app on the same phone (127.0.0.1). This does not leave the device.

## What we do not do
- We do not sell or transfer user data to third parties, except as described above to provide a feature you turned on.
- We do not use data for anything unrelated to blocking distractions, and not for advertising, profiling, creditworthiness or lending.
- We do not read your browsing history for any purpose other than applying your rules on your own device.

## Your control
Remove the extension and its stored data is deleted by the browser. You can delete the GitHub gist, your API key or your notification address at any time. Turning a feature off stops the data it sends.

## Contact
Questions: [your email address]
