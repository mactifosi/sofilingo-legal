# SofiLingo — public policy pages

Published at https://mactifosi.github.io/sofilingo-legal/

**Do not edit `index.html` here.** It is generated. The privacy policy's single
source is `docs/privacy-policy.md` in the (private) SofiLingo app repo, and this
page is built from it:

```bash
cd /path/to/sofilingo
/usr/bin/python3 tool/build_privacy_site.py ../sofilingo-legal/index.html
```

Then commit and push this repo. Editing the HTML directly would leave the app's
copy and the published copy disagreeing, which is worse than either being merely
out of date.

This repo is public because the App Store requires a publicly reachable privacy
policy URL. The app repo stays private; nothing but the policy is published here.
