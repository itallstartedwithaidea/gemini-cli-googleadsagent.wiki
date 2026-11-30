# Security update, Nov 29, 2026

- **Key alerts closed:** GitHub flagged 7 possible keys. All of them come from Google's upstream Gemini CLI code. Five are placeholder test values made of x's (commit `3b1dbcd4`), and two are Gemini CLI's public installed-app OAuth client (commit `d79dafc5`). None is ours, and all 7 alerts were closed with that explanation.

- GitHub now blocks force-pushes to `main` and deletion of `main` in this repo. Normal pushes and merges work as before.
