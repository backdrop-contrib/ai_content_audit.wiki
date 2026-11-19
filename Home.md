## AI Content Audit

Review published pages for redundant, outdated, or trivial content. Find exact duplicates and prioritize pages for review using age and optional traffic data. Administrators approve proposed changes before the module applies them.

## Requirements

Backdrop CMS 1.x, PHP 8.2 or later, and [AI](https://github.com/backdrop-contrib/ai). A text model is optional for the scan and required for AI summaries or draft edits. Exact duplicate detection works without AI Search.

## Set up and try it

1. Grant **Administer AI Content Audit** to the site managers who will review scans and approve actions.
2. At `admin/config/ai/content-audit/settings`, choose content types and set the batch size. Enable scheduled scans if needed.
3. Optionally upload a GA4 pageviews CSV or configure summary and draft-edit models.
4. Open the dashboard at `admin/config/ai/content-audit` and select **Scan now**.

## Features

- **Per-page ROT scoring** — every scanned page receives age, traffic, priority,
  similarity, and ROT classification data, including pages that do not belong
  to a duplicate set.
- **Age and staleness reporting** — the ROT report stores creation-based node
  age and last-updated age separately from the normalized 0–1 staleness score
  used for priority, so migration timestamps do not hide legacy content.
- **Similarity evidence without transitive clusters** — semantic search can
  identify near-duplicate pages for per-page ROT review, but related pages are
  not unioned into inferred duplicate groups.
- **Exact duplicate detection** — groups nodes only when their normalized title
  and full editable content match exactly. Shared topics, similar titles, and
  repeated campaign language do not create clusters.
- **Duplicate prioritization** — combines traffic (from uploaded GA4 CSV data)
  and age into a priority score for each exact duplicate set.
- **LLM-generated summaries** — optionally asks an AI model to summarize why
  each cluster is flagged and what action it recommends.
- **Automatic draft edit proposals** — optionally asks an AI model to draft
  updates on canonical pages for merge/refresh clusters and saves them as
  approval-gated revisions.
- **Action queue with approval gate** — proposed actions (prune, merge,
  retire, flag for review, proposed edits) are queued for administrator
  approval before any node is touched.
- **Recommendation workflow** — the ROT Scores view can be sorted by
  recommendation, and each recommendation links to a ROT detail page with a
  review decision or an Action Queue path.
- **Draft edit proposals** — an AI agent can save proposed text edits as a
  draft revision so admins can review a diff and approve or reject.
- **Incremental batch scanning** — large sites are scanned in configurable
  batches, resuming across cron runs.
- **Automated scheduling** — optionally runs a full scan on a configurable
  cron interval.
- **AI agent tool integration** — exposes a set of structured tools so an AI
  agent (via the AI Agents module) can query clusters, propose actions, and
  read node content programmatically.

## Usage

### Running a Scan

Go to **Admin → Configuration → AI → AI Content Audit**. Click **Scan now**
to start an incremental scan. Progress is shown on the dashboard. Large sites
may require multiple cron runs to complete.

The scan produces a ROT score for every page. It also produces **duplicate
sets** only for exact matches. Similarity evidence contributes to the page's
ROT classification, but semantically related pages are intentionally left out
of the duplicate/consolidation workflow unless their normalized full content
matches exactly.

If automatic draft edits are enabled, the module can also stage draft
revisions on canonical pages for high-value merge/refresh clusters. These are
saved as `edit_proposed` items with `pending` status and still require
administrator approval.

From an individual ROT detail page, **Suggest AI edit** uses the page's
editable source and ROT/lifecycle context to propose a refresh. It does not
merge pages, choose a canonical page, or publish anything; it creates the
same approval-gated `edit_proposed` revision used by the duplicate workflow.

### Reviewing Clusters

Go to **ROT Scores** to review every page from the newest scan. Filter by
Redundant, Outdated, Trivial, or Review. Use the **Recommendation** dropdown
to show only outcomes such as Retire, Refresh, Prune, Merge, or Review; use
**Sort by** separately to order the filtered results. Every row links to a
detail page. Go to
**Duplicates** to see exact duplicate sets ordered by priority. Click a
duplicate set to see:

- All member nodes with their individual scores.
- The selected working canonical page and the exact duplicate candidates.
- The LLM-generated summary (if configured).
- Recommended action for each node.

Historical runs remain available from **Runs**, but the default **Clusters**
view shows only the newest usable scan. A direct link to an older cluster is
marked historical so old labels are not mistaken for current findings.

### Approving Actions

Actions proposed by the scan (or by an AI agent) appear in the **Action Queue**
tab. This includes pending `edit_proposed` draft revisions, which can be
reviewed through their diff links before approval. Select pending items and
click **Approve selected**, then click **Apply approved** when ready. Approved
actions are then executed by the queue processor.

Possible actions per candidate node:

| Action | Effect |
|---|---|
| `prune` | Unpublishes an exact duplicate node. |
| `retire` | Unpublishes a fully stale, very low-traffic legacy page after administrator approval. |
| `merge` | Sends the node into consolidation review; no node is removed automatically. |
| `flag_for_review` | Adds a watchdog notice; no structural change. |
| `edit_proposed` | Applies a saved draft revision after admin approval. |
| `ignored` | Records the decision; no change to the node. |

## AI Agent Tools

When used alongside the AI Agents module, AI Content Audit exposes the
following tools for agent use:

| Tool | Description |
|---|---|
| `audit_list_clusters` | List clusters from the latest scan, filtered by state. |
| `audit_get_cluster` | Get full details for one cluster including candidate scores. |
| `audit_list_runs` | List recent scan runs with status and counts. |
| `audit_trigger_scan` | Trigger a scan batch immediately. |
| `audit_propose_action` | Propose an action for a candidate (queued for approval). |
| `audit_get_node_content` | Read current node text and any AI Content Lifecycle analysis. |
| `audit_propose_edit` | Save proposed text edits as a draft revision for admin review. |

All write operations (`audit_propose_action`, `audit_propose_edit`) are staged
for approval in the queue — the agent cannot apply changes directly.

## Troubleshooting

- If a large scan stays in progress, check the run status and ensure cron is processing batches. With AI Async enabled, check its job status as well.
- If a pair of similar pages is absent from **Duplicates**, compare their full editable content. Only exact matches after normalization qualify.
- If a summary or draft edit is missing, verify that the feature is enabled and the model resolves to a working provider.

When reporting an issue, include the module version, workflow, and any relevant error text. Remove credentials from logs before sharing. [Issue queue](https://github.com/backdrop-contrib/ai_content_audit/issues)
