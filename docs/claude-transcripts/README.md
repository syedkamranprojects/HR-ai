# Claude Code session transcripts

`2026-11-15-hr-ai-build-session-746a8ff6.jsonl.gz` is the Claude Code session in
which this repository's `on-boarding-agent` improvements, `job-posting-agent`
and the `hr-employee-assistant` plan were built. One JSON object per line.

```bash
gzip -dc 2026-11-15-hr-ai-build-session-746a8ff6.jsonl.gz | less
```

It is a **redacted** export, a snapshot taken on 2026-11-15:

- API keys, secrets and tokens are replaced with `[REDACTED:<name>]`.
- Every email address is replaced with `[REDACTED:email]`.
- Embedded screenshots and binary blobs are removed, since text inside an image
  cannot be redacted.

Redaction is by exact value (taken from the local `.env` files) plus patterns for
common key formats, and every line was re-parsed and re-scanned afterwards. If you
find a credential in here anyway, treat it as exposed and rotate it.
