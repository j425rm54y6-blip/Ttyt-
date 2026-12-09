# Two workflows in this folder

| File | Video source | Cost per video |
|---|---|---|
| `house-build-veo3-shorts.json` | AI generated with Google Veo 3.1 | about $6 to $26 |
| `house-build-free-stock-shorts.json` | Free Pexels stock footage, joined with ffmpeg | $0 |

## Free variant (no AI generation, $0)

`house-build-free-stock-shorts.json` swaps Veo for **real construction footage from Pexels**. It searches Pexels for 8 portrait clips (empty lot, excavation, foundation, framing, roof, interior, kitchen, finished house), trims or loops each to 7.5 s, normalises them to 1080x1920, and joins them into exactly 60 s. Publishing is identical to the Veo version. Pexels credit is added to the description automatically.

What I checked: the Pexels video search API (`GET /v1/videos/search`, free key, portrait filter, default 200 requests/hour, 20,000/month, credit requested), and the ffmpeg normalise-and-join command, which I ran on test clips. n8n nodes are the same ones as the Veo workflow (HTTP Request, Read/Write Files, Execute Command, YouTube).

Setup: get a free key at pexels.com/api, create a **Header Auth** credential (name `Authorization`, value your key), then do the same n8n server setup (ffmpeg and Execute Command) and the platform setup below. Nothing else costs money.

Honest trade-offs:
- It is a **montage of stock clips, not one continuous house**. Each clip shows a different real site, so it will not look like one house being built. That is the price of free.
- Anyone can use the same Pexels clips, so videos may look similar to other channels. Reused or low-effort content can limit reach or monetisation on YouTube, TikTok and Meta.
- The clips have no sound. The workflow adds silent audio so every platform accepts the file. Add music only if it is royalty-free.
- It is **free only if you already self-host n8n** (the software is free, a server may not be). n8n Cloud has no ffmpeg.
- Free **AI** video generation is not a reliable option. Open-source models (for example Wan or LTX-Video) need a GPU. Colab and Hugging Face free GPU spaces cannot be driven dependably from n8n and have small daily limits, so I did not build on them. I did not test those services. Veo has no free API tier today.
- Posting APIs are free, but have limits: YouTube Data API gives a daily quota (about 6 uploads a day by default, verify in your console), Meta allows 30 Reels per Page and 100 Instagram posts per day, and the approval or audit steps below still apply.

# House build in 60 seconds: Veo to YouTube, Facebook, Instagram and TikTok

Import `house-build-veo3-shorts.json` into n8n (**Workflows > Import from file**). It follows the same `nodes / pinData / connections` format as the three official templates in `../examples/`.

One run produces one 60-second, 9:16 video that tells the story of building a whole house, from an empty lot to a finished home, and publishes it to four platforms.

## How it works

1. **Config** holds every setting you edit (project ID, bucket, page IDs, privacy). All credentials are placeholders.
2. **Build Scenes** creates 8 prompts (one per construction stage) that share one house description so the house looks the same in every clip.
3. **Loop Over Scenes** generates the clips one at a time with Veo: submit, wait, poll until done, download from Cloud Storage, save to disk.
4. **Stitch Clips With ffmpeg** joins 8 x 8 s = 64 s and trims to exactly 60 s at 1080x1920, 30 fps, H.264 + AAC (this meets the Facebook and Instagram Reels specs).
5. **Publish** to YouTube Shorts, Facebook Reels, Instagram Reels and TikTok in parallel.

## What I verified in the n8n repo and the platform docs

| Question | Answer |
|---|---|
| Does n8n have a native Veo node? | Yes in code: `Google Gemini` node (`@n8n/n8n-nodes-langchain.googleGemini`), resource Video > Generate, Veo models only. **I did not use it**, because Google's deprecation page shows every Veo model on the Gemini API (AI Studio key) is shut down (the 3.1 previews on Oct 22 2026, the 3.0 and 2.0 models on Jun 30 2026). The native node only talks to that API. Veo 3.1 is still available as GA on Vertex AI (`veo-3.1-generate-001`, `veo-3.1-fast-generate-001`), so the workflow calls the Vertex REST API with the **HTTP Request** node. |
| Can one Veo call make 60 s? | No. Veo 3.1 makes 4, 6 or 8 second clips. The workflow makes 8 clips of 8 s. |
| How are clips stitched? | **Execute Command** node running `ffmpeg` (self-hosted n8n only). n8n has no built-in video editing node. If you use n8n Cloud, replace the stitch step with an external render API called through HTTP Request. |
| YouTube | Native **YouTube** node, Video > Upload. |
| Facebook Reels | HTTP Request against the Graph API Reels endpoints (`video_reels` start, `rupload.facebook.com` upload, finish). The native Facebook Graph API node cannot do the binary upload to `rupload.facebook.com`. |
| Instagram Reels | HTTP Request, Graph API resumable upload (container with `upload_type=resumable`, upload to `rupload.facebook.com/ig-api-upload/...`, then `media_publish`). This avoids needing a public video URL. |
| TikTok | HTTP Request, Content Posting API `FILE_UPLOAD` (init, then PUT to the returned `upload_url`). No native node. |

## Setup

### 1. n8n server (self-hosted)
- `ffmpeg` must be installed on the n8n host or container. The official n8n Docker image does not include it, so build a small image on top of it.
- The **Execute Command** node is disabled by default in n8n 2.x. Enable it with `NODES_EXCLUDE=[]` (this allows all excluded nodes, so understand the security impact).
- The workflow writes to `/home/node/.n8n-files/house-build` (the default allowed folder for the file nodes). Change `workDir` in **Config** if your install differs.
- Clips and the final video are kept on disk after each run (about 100 MB per run). Clean them up occasionally.

### 2. Veo on Google Cloud (Vertex AI)
1. Create or pick a Google Cloud project with billing and enable the Vertex AI API.
2. Create a Cloud Storage bucket in the same project. Put its name in `gcsOutputBucket`, and your project ID in `gcpProjectId`.
3. In n8n create a **Google OAuth2 API** credential with scope `https://www.googleapis.com/auth/cloud-platform`. The signed-in user needs Vertex AI user and Storage object admin on the bucket. Attach it to the three Veo/Download nodes.
4. Veo 3.1 is only listed in `us-central1`, and the model page lists "fixed quota" and "provisioned throughput" rather than pay-as-you-go. You may need quota approval from Google before the first call works.

### 3. YouTube
Create a **YouTube OAuth2 API** credential (Google Cloud project with YouTube Data API v3 enabled). Unverified API projects upload as private only. Keep `youtubePrivacy` at `private` until your project passes Google's audit. Shorts are detected automatically for vertical videos up to 3 minutes; the title also carries `#Shorts`.

### 4. Facebook and Instagram
You need a Meta developer app, a Facebook Page, and an Instagram professional (business or creator) account connected to that Page.
- Facebook Reels: Page access token with `pages_show_list`, `pages_read_engagement`, `pages_manage_posts`. Put the Page ID in `facebookPageId`.
- Instagram: access token with `instagram_basic` and `instagram_content_publish` (plus `pages_read_engagement`). Put the account ID in `instagramUserId`.
- In n8n create two **Header Auth** credentials, name `Authorization`, value `OAuth <your token>` (the word OAuth, a space, then the token). One for Facebook, one for Instagram (they can hold the same Page token).
- Posting to people outside your app's own roles needs Meta app review (Advanced Access). Without it you can only post to accounts that have a role on the app.

### 5. TikTok
Register an app at developers.tiktok.com, add the Content Posting API product, and get a user access token with scope `video.publish` (or `video.upload`). Create a **Header Auth** credential named `Authorization` with value `Bearer <token>`.
- Until TikTok audits your app, every post is forced to private (`SELF_ONLY`). `tiktokPrivacyLevel` is set to that on purpose. Change it after approval.
- TikTok access tokens expire after about 24 hours. This workflow does not refresh them, so update the credential or add a refresh step before scheduling it.

## Costs and limits

- **Veo**: about 64 seconds of video per run. Public per-second prices I found for Veo 3.1 (with audio, 720p/1080p): Standard $0.40, Fast $0.10 to $0.12. That is roughly **$25.60 per run on Standard or $6.40 to $7.70 on Fast** (default is Fast). Check Google's current pricing before scheduling.
- **Generation time**: clips run one after another, about 1 to 3 minutes each, so expect 10 to 25 minutes per video.
- **Veo clips are independent**, so the house can drift slightly between clips even with the shared description. Add a `seed` or image references if you need tighter continuity.
- **Safety filters** can block a clip. The workflow stops with a clear error and tells you which scene to reword.
- **Meta rate limits**: 30 API-published Reels per Page and 100 posts per Instagram account in 24 hours. Instagram can take a minute to process the video, so there is a 60 s wait and the publish step retries up to 5 times.
- **AI disclosure**: the Instagram and TikTok calls set the AI-generated flags (`is_ai_generated`, `is_aigc`). Veo output also carries a SynthID watermark. Keep the flags on.
- The default schedule trigger (weekly, Monday 9:00) is **disabled**. Test with the manual trigger first and run it on private/test accounts.

## Not tested

I could not run this against real accounts or a real n8n instance. Node types and parameter names were checked against the n8n source (`n8n-io/n8n`) and endpoints against Google, Meta and TikTok docs, but you should do a first run with `youtubePrivacy` private, TikTok `SELF_ONLY`, and Fast model, and expect to tweak small things.
