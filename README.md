# Developer website (privacy policies + app-ads.txt)

One small site that serves every app you publish. Hosted free on GitHub Pages.

## Files
- `index.html` — landing page, lists your apps and links to each policy.
- `compliance-calendar/privacy.html` — privacy policy for Compliance Calendar India.
- `app-ads.txt` — AdMob authorisation file (fill in later, see the file's comments).

## Before you upload — one placeholder left
The developer name is already set to **Avyaya Apps**. Replace only:
- `[your-email]` → your contact Gmail, everywhere it appears in index.html and privacy.html.

(Quick way: open each file in a text editor and use Find & Replace on `[your-email]`.)

## Put it live on GitHub Pages (free, ~5 minutes)
1. Create a free GitHub account (if you don't have one).
2. Create a new PUBLIC repository. To also host app-ads.txt at the site root, name the
   repo exactly `YOURUSERNAME.github.io` (replace with your real username).
3. Upload all these files, keeping the `compliance-calendar` folder as-is
   (GitHub: "Add file" -> "Upload files", then drag the folder in).
4. Repo -> Settings -> Pages -> Source: "Deploy from a branch", Branch: `main`, folder `/root`. Save.
5. Wait 1-2 minutes. Your site is live at:
   - Home:           https://YOURUSERNAME.github.io/
   - Privacy policy: https://YOURUSERNAME.github.io/compliance-calendar/privacy.html
   - app-ads.txt:    https://YOURUSERNAME.github.io/app-ads.txt
6. Use the privacy-policy URL in the Play Console listing and in the app's About screen.

## Play Console "Data safety" — what to declare (because of AdMob)
- Does the app collect or share user data? -> YES (via the ads SDK).
- Data types: "Device or other IDs" (the advertising ID), collected & shared, for
  "Advertising or marketing". AdMob may also use approximate location / app activity for ads —
  check the current AdMob "Data safety" guidance and tick what applies.
- Is data encrypted in transit? -> Yes.
- Can users request deletion? -> No account, so data is removed by uninstalling.
- You (the developer) collect no personal data yourself.

Keep this declaration consistent with the privacy policy above, or the app can be rejected.
