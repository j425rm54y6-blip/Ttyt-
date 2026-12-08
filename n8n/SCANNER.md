# Web scanner to playbook skill

`web-scanner-to-skill.workflow.json` takes `{ "url": "https://..." }`, `{ "urls": [...] }` or `{ "topic": "..." }` on `POST /webhook/scan-to-skill`, reads only what a signed-out visitor can reach, and returns a cited `SKILL.md` packaged as a playbook (Trigger, Inputs, Steps, Outputs). Review every skill before an agent runs it.

Nodes used are real n8n nodes, checked against n8n-io/n8n: Webhook, Code, Switch, HTTP Request, Execute Command, Read/Write Files from Disk, Anthropic (image > analyze, binary input), Basic LLM Chain with Anthropic Chat Model, No Operation, Respond to Webhook.

## Revenue focus and always-learning
- A daily Schedule Trigger runs the scanner on the topics in `Learning Topics (edit me)`; change that list to what you want learned. Disable the trigger to stop it.
- Every skill gets a `REVENUE_SCORE` 0-5, a monetization path, up to 5 agent tasks (role, task, success metric, first action) and the evidence of results the source actually shows. Unproven income claims are graded folklore. The score reflects how concrete and evidenced the source's tactic is, not a forecast of income.
- Skills are saved to `/home/node/.n8n-files/skill-queue/` as `needs-review`, best score first. Agents should only run skills you approve.
- No workflow can guarantee revenue. This finds and packages monetization tactics faster; revenue comes from running them.

## What works with no login and no third-party key
| Source | How | Caveat |
|---|---|---|
| Articles, blogs, docs, any public page | Jina Reader (`r.jina.ai`) for text, headless Chromium screenshot read by Claude vision | Free tier is rate-limited. Paywalls and bot walls return thin content, flagged in the output. |
| Public Reddit threads | Reddit `.json` endpoint | Often 403/429 from cloud or data-centre IPs. Works best from a home or residential IP. |
| Topic search | DuckDuckGo HTML results, top 3 links | Unofficial and fragile; may rate-limit. Fallback: send URLs. |
| Public YouTube/TikTok/Instagram/X/Facebook post pages | Screenshot plus page text only | You get title, caption and thumbnail at best, usually a login wall. Not the video. |

You still need an Anthropic API key (for Claude) and a host with Chromium and the Execute Command node enabled (`NODES_EXCLUDE='[]'`).

## Plugging in Instagram, TikTok, X, Facebook, YouTube
These links take a separate `social` route through an optional `Read Social (Agent-Reach, optional)` node. Install Agent-Reach on the n8n host and add that platform's session or key once: its read is then merged into the content. With nothing installed the step fails quietly and the scan continues on the public page text and screenshot, so nothing breaks either way.

## What does not work without keys or logins
- Video content (what is said or shown): `youtube-to-skill` and `social-to-skill-vision` use Supadata (free-tier key) and Gemini (key) for that.
- Instagram, TikTok, X: anonymous scraping is blocked or login-gated beyond a single post's preview. Full coverage needs Agent-Reach with a saved session of your own account, or a paid scraping API.
- "Scan the whole internet": there is no keyless, loginless way to crawl at scale. Topic search finds a handful of pages per run.

## Realistic next step
Run this workflow for articles and Reddit, keep the video workflows for video, and add one paid or logged-in source (for example Apify actors or your own Agent-Reach session) per platform you actually need. Then add a scheduled trigger and a review queue so the "CEO employee" agent only runs skills you approved.

Also fixed: page text from Jina is now actually passed to the skill extractor.

Not yet tested live: the build environment had no outbound internet, so the workflow has been checked for valid JSON, node names, and connections, but not executed.
