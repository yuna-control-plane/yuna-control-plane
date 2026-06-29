# Yuna Control Plane

Service account for Yuna Health engineering automation.

**What it is** — the author identity that Yuna's automation and scheduled jobs
use to commit code and open pull requests, so automated changes are attributed
to a clearly-labeled service account instead of an individual's personal account.

**How it works** — it opens pull requests; it does not merge them. A human
reviews and approves every pull request before it lands. The account has
standard write access (no administrative permissions) on the repositories
it serves.

**Operated by** — Yuna's Office of the CEO. Questions: #engineering or grant@yuna.io.
