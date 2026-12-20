# Tanmay Korate

**Backend Engineer** · Java · Spring Boot · Python · C++ · MySQL · SQLite  
*Building systems that stay calm when traffic gets loud.*

---

### How I Think About Systems

1. **Contracts over guesswork:** Every endpoint, event, or query has clear inputs, failure modes, and invariants—if a caller sends garbage, the boundary rejects it loudly and cleanly.
2. **Data holds the truth:** Application code restarts and scales horizontally; poorly indexed tables and loose constraints linger forever. I treat schema design and transactions as first-class architecture.
3. **Earn the complexity:** Start with a clear monolith or service, instrument what actually happens, and introduce queues, caches, or extra hops only when real bottlenecks demand them.

---

### Live Engineering Log

<!-- LIVE_LOG_START -->
> **Status:** `ACTIVE_BUILD` · **Last Sync:** `Auto-updated via GitHub Actions`  
> **Primary Track:** Spring Boot APIs, relational data modeling & system design  
> **Current Note:** Tightening request validation, transaction boundaries, and readable error responses across backend services.
<!-- LIVE_LOG_END -->

---

### Core Stack

* **Backend & APIs:** Java, Spring Boot, Python, Flask, Maven
* **Persistence:** MySQL, SQLite
* **Languages & Workflow:** C++, Git, GitHub

---

### Setup for Auto-Updating `Live Engineering Log`

Create `.github/workflows/sync-readme.yml` in your `Tanmaykorate01/Tanmaykorate01` repo if you want the log block above to stamp the latest UTC sync time and repo pulse automatically:

```yaml
name: Sync Live Engineering Log

on:
  schedule:
    - cron: "0 */8 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  update-log:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Update live log timestamp
        run: |
          python3 - <<'EOF'
          from datetime import datetime, timezone
          from pathlib import Path
          import re

          path = Path("README.md")
          text = path.read_text(encoding="utf-8")
          stamp = datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M UTC")

          new_block = f"""<!-- LIVE_LOG_START -->
          > **Status:** `ONLINE` · **Last Sync:** `{stamp}`  
          > **Primary Track:** Spring Boot APIs, relational data modeling & system design  
          > **Current Note:** Shipping incremental backend improvements and sharpening system design fundamentals.
          <!-- LIVE_LOG_END -->"""

          updated, count = re.subn(
              r"<!-- LIVE_LOG_START -->.*?<!-- LIVE_LOG_END -->",
              new_block,
              text,
              flags=re.DOTALL,
          )
          if count:
              path.write_text(updated, encoding="utf-8")
          EOF

      - name: Commit changes if README updated
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git diff --quiet || (git add README.md && git commit -m "chore: sync live engineering log" && git push)
