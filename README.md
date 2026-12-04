# egs-reels-scheduler

Publish **Instagram Trial Reels** on a schedule from GitHub Actions. No server, no computer left on, no cost.

Built for [El Gran Sueño](https://elgransueno.org), a one-person Christian media project, and shared so other small churches, ministries and creators can use it too.

## What it does

Every 5 minutes a GitHub Actions workflow runs `publish.py`, which:

1. Reads the queue in `schedule.json` and the log in `published.json`.
2. For each reel whose time has come and that is not published yet, signs a temporary link to the video in a private Cloudflare R2 bucket.
3. Creates a Trial Reel container through the Instagram Graph API (`trial_params`), waits until Meta finishes processing the video, and publishes it.
4. Saves the new `media_id` in `published.json` and commits it, so the same reel is never published twice.

It also checks the access token on every run and warns in the log when it is about to expire. It publishes at most 5 reels per run (`MAX_PER_RUN`), and two runs never overlap.

## Setup

1. Fork or copy this repository.
2. You need an Instagram professional account linked to a Facebook Page, a Meta app with content publishing permission, and a long lived Page access token.
3. Create a private Cloudflare R2 bucket and an API token that can read it. Upload your videos there.
4. Add these secrets in **Settings > Secrets and variables > Actions**:

| Secret | What it is |
| --- | --- |
| `IG_ACCESS_TOKEN` | Long lived Page access token |
| `IG_USER_ID` | ID of the Instagram professional account |
| `GRAPH_API_VERSION` | Optional, defaults to `v26.0` |
| `APP_ID`, `APP_SECRET` | Optional, only used to check when the token expires |
| `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET` | Cloudflare R2 access |

5. Add your reels to `schedule.json` and push. You can also start a run by hand from the **Actions** tab.

## The queue: `schedule.json`

```json
[
  {
    "when": "2026-09-01T14:38:00",
    "r2_key": "my-folder/my-reel.mp4",
    "job_id": "my-reel-001",
    "graduation": "MANUAL",
    "caption": "Text of the post #hashtags"
  }
]
```

- `when`: publish time in **UTC**. GitHub's scheduler can run a few minutes late.
- `r2_key`: path of the video inside the bucket.
- `job_id`: unique name for the item. `published.json` uses it to know what is already done.
- `graduation`: what happens after the trial. `MANUAL` means you decide in the Instagram app whether it goes to your followers.
- `caption`: the text of the post.

## Good to know

- Secrets live only in GitHub Secrets, never in the repository. The token is masked in the logs.
- Meta limits how many Trial Reels an account can publish through the API per day. In our case the fourth one of the day was rejected with error code 9, subcode 2207078. Spread them out.
- Code comments and log messages are in Spanish.
- `docs/` is our own publishing dashboard, served with GitHub Pages. You don't need it and can delete it in your copy.

## License

MIT. See [LICENSE](LICENSE).
