# LS Mail org service uptime

Every 5 minutes, GitHub Actions checks the org service's public health route
from outside. If two checks a minute apart both fail, it opens an issue
labelled `down`, which makes GitHub email the owner. It closes the issue once
the service answers again.

- **Up** means the service answered for itself: `401` with its
  `authentication_error` envelope (no sign-in is sent), or `200`.
- **No secrets.** The URL is the one the apps already carry.
- **Public** so that Actions minutes are free. A private repository would use
  about 8,600 minutes a month, more than the free allowance.
- **Runbook:** `briefs-2010/MINI-PRODUCTION-RUNBOOK.md` on the Mac mini.
