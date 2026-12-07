# GitHub Streak Drip, runbook

Automation that keeps the GitHub contribution graph green with **real content, not empty commits**. Once a day it appends one genuine SEO / AEO / GEO tip to this repo's `README.md` and commits it, at a random non-morning time so the activity looks organic.

- **Workflow file:** [`streak-drip.n8n.json`](./streak-drip.n8n.json)
- **Runs on:** n8n at `n8n.asquareaidigitallabs.co.uk`
- **Target repo:** `anirudh-katti/seo-aeo-geo-tips`
- **Status:** Published (active)

---

## How it works

Six nodes, run in order:

1. **Daily trigger (00:10)** , schedule trigger, fires once a day at 00:10 Europe/London.
2. **Pick random time** , Code node. Chooses a random time *today* from eligible hours and returns it as a UTC timestamp.
   - Eligible: 12:00 to 05:00 (afternoon, evening, night, pre-dawn). So sometimes ~02:30.
   - Blocked: 05:00 to 11:59 (no mornings). Hour 00 is dropped to avoid clashing with the trigger.
3. **Wait until that time** , waits until the timestamp from step 2.
4. **Get README** , HTTP GET of `contents/README.md` (returns the current content, base64, plus its `sha`).
5. **Build tip commit** , Code node. Counts the `<!-- tip -->` markers already in the README, that count is the index into the embedded tip queue, formats the next tip, and builds the commit body.
6. **Commit tip** , HTTP PUT to `contents/README.md` with the new content.

Commits are authored as `226183251+anirudh-katti@users.noreply.github.com` (the GitHub noreply address) so they **count toward the contribution graph** while keeping the real email private.

---

## How to run / re-import it

The workflow already lives in n8n. You only need these steps to rebuild it from scratch (new machine, new n8n, etc.).

1. **Create the credential** in n8n: *Create credential -> GitHub API*.
   - Github Server: `https://api.github.com`
   - User: `anirudh-katti`
   - Access Token: a fine-grained GitHub PAT (see below). Save, it should say "Connection tested successfully".
2. **Import the workflow:** new workflow -> paste the contents of `streak-drip.n8n.json` onto the canvas (or *... menu -> Import*).
3. **Attach the credential to both globe nodes** (*Get README* and *Commit tip*): open each, under *GitHub API* pick the credential. Both must be set, the second one does not always auto-fill.
4. **Publish** the workflow. It now runs on the daily schedule.

### The GitHub token (PAT)

- github.com/settings/personal-access-tokens -> **fine-grained** token.
- Repository access: **Only select repositories** -> `seo-aeo-geo-tips`.
- Permissions -> **Contents: Read and write** (Metadata read is added automatically).
- Name: `n8n-git-drip`. Expiry: your choice.
- The token is secret, it is never stored in this repo. If it leaks or expires, generate a new one and paste it into the same n8n credential.

---

## Maintenance

### Top up the tip queue
The tip list is embedded in the **Build tip commit** Code node as the `TIPS` array (30 tips to start, about a month). When the index passes the end it wraps and repeats. Before that happens:
1. Open the workflow -> **Build tip commit** node.
2. Add more `{ "t": "Title", "b": "Body" }` entries to the `TIPS` array.
3. Keep titles short and bodies 2 to 3 sentences, one concrete action each. Colon separator in headings, never an em dash.
4. Publish.

### Pause it
Toggle the workflow to unpublished/inactive in n8n. The streak will stop the next day.

### Test without waiting
The **Wait until that time** node makes a manual run hang until the random time. To test now: select that node, press `d` to deactivate it, run the workflow once (it commits immediately), then press `d` again to re-enable and republish.

---

## Troubleshooting

- **"Credentials not found" on Commit tip** , the credential did not attach on import. Open the node and select it manually.
- **409 / "does not match"** , the `sha` is stale. The workflow always GETs the README immediately before the PUT, so this only happens if something else committed in between. Re-run.
- **No commit appeared but the run was green** , check the Commit tip node output for the returned `commit.html_url`.
- **Commits not showing on the graph** , confirm the author email is the `...@users.noreply.github.com` address and that it is attached to the GitHub account.

---

Built as part of Anirudh Katti's GitHub presence. Content repo: [seo-aeo-geo-tips](https://github.com/anirudh-katti/seo-aeo-geo-tips).
