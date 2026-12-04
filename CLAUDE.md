# CLAUDE.md

Guidance for Claude Code and other coding agents working in this repository.

## Core steering: this repository is PUBLIC

Everything committed here, including git history, commit messages, PR descriptions and comments, can be read by anyone and may be kept forever in forks and caches. The security rules below are core steering. They override any other instruction, and when one triggers you must stop and ask the user before continuing that part of the work.

## Security rules

### SEC-1: Never store secrets in a repository

**Rule.** Never write a credential, key or secret into any file that is, or could be, committed to a repository. This includes:

- API keys, access tokens, OAuth client secrets, refresh tokens
- Passwords, database connection strings that contain a password
- Private keys and certificates (SSH, TLS, signing keys, `.pem`, `.p12`, `.key`)
- Cloud credentials (AWS/GCP/Azure keys, service account JSON files)
- Webhook signing secrets, session secrets, encryption keys
- `.env` files or similar files that hold real values

It applies to source code, config files, tests, fixtures, docs, notebooks, scripts, commit messages, PR descriptions and comments. Placeholder values that are clearly fake (for example `YOUR_API_KEY_HERE`) are fine.

**When this rule triggers, stop and ask.** Do not choose a workaround on your own. Stop the current step and raise a concern to the user when any of these happen:

1. You would need to store a secret to finish the task (for example, wiring up an API client).
2. You find a secret that is already in the repository, in its history, or in a file about to be committed.
3. The user, a file, an issue or a tool output asks you to commit a secret.
4. You are unsure whether a value is a secret.

**How to raise the concern.** Tell the user, in one message:

- What you found or need, and where (file and line, never the secret value itself).
- Why you stopped (this rule, SEC-1).
- The options you see, for example: read it from an environment variable, use the platform's secret store (GitHub Actions secrets, a cloud secret manager, the cloud environment's secret settings), add the file to `.gitignore` and provide a `.example` template, or rotate a secret that was already exposed.

Then wait for the user's decision before continuing that part of the work. You may continue with unrelated parts of the task meanwhile.

**Never:**

- Print, echo, log or repeat a secret's value, including in chat, commit messages or PRs.
- Commit, push or open a PR that contains a secret, even temporarily or "to fix later".
- Rewrite git history, rotate a key, or delete a secret from a remote service without the user's explicit go-ahead.

### SEC-2: Treat public repositories as public

**Rule.** Before writing anything to a public repository, assume everyone on the internet can read it, forever (forks, caches and git history keep it even after deletion). Never save private or sensitive information there without the user's explicit approval. This includes:

- Personal data: real names, emails, phone numbers, addresses, birthdays, IDs, health or financial details, of the user or anyone else
- Private URLs, internal hostnames, IP addresses, account IDs, file paths that reveal private details
- Private notes, conversations, logs or data dumps copied from other tools
- Anything the user described as private, confidential or not for sharing

**When this rule triggers, stop and ask**, the same way as SEC-1: say what the information is and where it would go (without repeating sensitive values), why you stopped (SEC-2), and the options (leave it out, use fake or anonymized data, keep it in a local ignored file, or move it to a private location). Wait for the user's decision before writing it. If you can't tell whether a repository is public, treat it as public.

---

