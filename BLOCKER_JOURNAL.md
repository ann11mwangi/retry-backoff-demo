# Learning & Blocker Journal — Retry + Exponential Backoff

**Assignment:** Independent Learning & Blocker Log (Solo Recon)
**Tool assigned:** Retry + Exponential Backoff

## Starting Point

I hadn't built a retry mechanism before. I understood the general idea (try again if something fails) but not how to space out retries properly or why doubling the delay matters. Went in cold, no direct how-to help from teammates or instructor, per the non-negotiable rule.

## Resources Consulted

- MDN docs on Promises and `setTimeout` to understand how to build a delay function in JavaScript
- General reading on why exponential backoff is used in distributed systems (avoiding "thundering herd" problems where many clients retry at once and overwhelm a recovering server)
- Node.js docs on `async/await` error handling with `try/catch`

## Build Log

**Setup**
Initialized the project, set up `package.json`. Straightforward.

**Mock endpoint**
Built `mockEndpoint.js` to simulate a flaky API — fails twice, succeeds on the third call, using a counter variable. No issues here.

**Basic retry loop**
Wrote a first pass of the retry function without any delay, just to confirm the retry-on-failure logic worked before adding timing complexity.

**Adding exponential backoff**
This is where I had to think carefully about the math. Used `baseDelayMs * Math.pow(2, attempt - 1)` to calculate delays of 1s, 2s, 4s. Initially got the exponent wrong and produced delays of 2s, 4s, 8s instead of starting at 1s — traced it to using `attempt` instead of `attempt - 1` in the exponent. Fixed by testing the formula with sample values before running the full script.

**Off-by-one in attempt counter**
While testing, noticed the function was running one extra retry beyond what I expected — it was attempting 5 times instead of 4 (1 initial + 3 retries). Traced it to the loop condition using `<=` where it should have accounted for the initial attempt separately. Fixed the loop bounds and re-tested to confirm exactly 4 total attempts (1 initial + 3 retries) matched the 1s/2s/4s spec.

**Wiring it together**
Connected `mockEndpoint.js` and `retry.js` through `index.js`. Ran `node index.js` and confirmed the full flow: two failures, correct delays, success on the third attempt.

## Git / GitHub Blockers (real, encountered during submission)

These weren't code issues but they genuinely blocked me from submitting, so I'm logging them as part of the troubleshooting process:

1. **Bracket placeholder left in remote URL** — copied a command that used `<username>` as a placeholder and pushed it literally, including the angle brackets. Git returned a `400` error. Diagnosed by re-reading the exact remote URL with `git remote -v` and noticing the stray `< >` characters. Fixed by removing the remote and re-adding it with my actual GitHub username.

2. **Used display name instead of username** — made the same mistake a second time, but with my GitHub display name ("Ann Mwangi", with a space) instead of my actual username. The space caused PowerShell/Git to misinterpret the command and dump a help menu instead of a URL error. Learned that GitHub display names and usernames are different things, and usernames never contain spaces.

3. **DNS resolution failure** — hit `Could not resolve host: github.com`, unrelated to the syntax errors above. This was a temporary network/connectivity issue on my end, not a Git problem. Resolved itself once my connection stabilized.

4. **"remote origin already exists"** — after fixing the URL, tried to add the remote again without removing the old one first, which Git correctly rejected. Fixed by running `git remote remove origin` before re-adding.

Push succeeded after these were resolved: 13 objects transferred, `main` branch tracked to `origin/main`.

## Outcome

Working prototype confirmed via console output: two simulated failures, backoff delays of 1s/2s/4s, success on the third attempt. Repo pushed to GitHub with incremental commit history reflecting each build stage.

## Reflection

Most of my actual friction wasn't in understanding the pattern conceptually — it was in getting the exponent math exactly right and in git/GitHub mechanics I'd underestimated (placeholder syntax, username vs. display name). Good reminder to slow down and read command output literally rather than assuming I know what a placeholder or error message means.
