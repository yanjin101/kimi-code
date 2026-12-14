---
'@moonshot-ai/agent-core-v2': patch
---

Match `fs:list` gitignore entries by entry type so negated directory rules such as `/*` with `!/docs/` are honored; the previous bare-name check hid re-included directories.
