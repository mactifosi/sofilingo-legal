# SofiLingo — public policy pages (retired)

**This repo is retired and archived.** The privacy policy now lives at
<https://sofilingo.com/privacy>, served from the SofiLingo website repo and
generated from the same source it always was: `docs/privacy-policy.md` in the
(private) app repo.

`index.html` is no longer generated. It is a permanent redirect page, kept so
that anyone holding the old URL — a bookmark, a cached App Store field, a Play
Store data-safety form — still arrives at the policy rather than a 404.

## Why this existed

The App Store requires a publicly reachable privacy policy URL, and the app repo
is private. This repo was the smallest way to publish one page without making
anything else public.

That reason is gone: sofilingo.com is public, serves the policy from the same
source, and does it in the app's own design. Two published copies of one legal
document is one more than is useful.

## If you need to change the policy

Edit `docs/privacy-policy.md` in the app repo and run `tool/build_privacy_all.sh`.
Nothing here needs touching, and nothing here should be edited by hand.
