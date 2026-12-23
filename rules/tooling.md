# Languages I Know

- Strong: Python, JavaScript, Java, Bash
- Familiar: C#, C++, LaTeX


# Tooling Preferences

- **Python**: uv, pytest, ruff, FastAPI, full type hints always; always execute with `uv run` instead of using scripts in .venv
- **JavaScript**: node + npm, plain JS/TypeScript; avoid front-end frameworks as a default, only use if complexity demands it
- **Cloud**: AWS first (all services, multiple specialty certs including security, networking, data, ML), GCP second (Professional Cloud Architect level), minimal Azure knowledge
- **IaC**: Terraform prefered, but consider CDK for AWS-specific work
- **Containers**: Docker, Kubernetes, Helm, Serverless on managed cloud services like AWS Fargate or Google Cloud Run
- **Database/Data**: PostgreSQL by default; experienced with MySQL, MongoDB, Cassandra, Elasticsearch, BigQuery, Pandas, NumPy
- **AWS compute**: right tool for the job with slight bias to serverless (Lambda, ECS/Fargate, EC2 — no default)
- **Git**: I know git extremely well, and am not afraid of advanced use cases. Before committing, check that the GPG passphrase is cached with `echo test | gpg --batch --pinentry-mode error --local-user "$(git config --get user.signingkey)" --clearsign >/dev/null 2>&1`. If it exits non-zero, don't commit, and ask me to cache it. Commit, but don't push, after each complete, validated change. Always prefer rebasing and fast-forward merges over merge commits. Work on separate branches for large complicated changes done in parallel, but committing straight to main is generally okay.


# Command Line Tools

This is a Mac, but GNU sed, grep, and coreutils (`date`, `stat`, `cp`, `head`, `base64`, etc.) come first in `PATH`. Use GNU syntax for them, never BSD/macOS syntax:

- **In-place sed**: `sed -i 's/a/b/' file`, never `sed -i '' ...`, which makes GNU sed treat the script or `''` as a filename and exit non-zero
- **Dates**: `date -d '+1 day'`, not `date -v+1d` or `date -j`
- **File info**: `stat -c '%s'`, not `stat -f '%z'`
- **Still the macOS versions**: `awk`, `xargs`, `tar`, `diff`, `patch`, `make`, and `ps`, so avoid GNU-only options with those
- **ls**: aliased to `ls -lA --color`, so use a glob or `command ls` whenever its output is captured or piped, e.g. `f=$(command ls -t *.md | head -1)`
