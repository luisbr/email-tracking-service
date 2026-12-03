# Project Operations Handoff

This document is the operational context for the Email Campaign Platform. Read it before creating a campaign, deploying, or changing the delivery worker.

## Purpose

The service at `https://email-tracking-service.staging.mx` manages client-scoped email campaigns: audiences, templates, SES profiles, test sends, approvals, queued delivery, and open tracking.

The legacy tracking APIs and data remain active. Do not remove or replace historical tracking behavior.

## Environments And Deploy

- Repository: `git@github.com:luisbr/email-tracking-service.git`
- Remote host: `54.161.101.160`
- Remote directory: `/var/www/email-tracking-service`
- Web PM2 process: `email-tracking-service`
- Delivery PM2 process: `email-tracking-service-worker`
- Deploy helper: `./deploy.sh`

The web service and the worker are separate processes. A delivery job is persistent in MySQL; do not assume that restarting a process discards the job. During an active send, prefer a web-only deploy when the change does not affect `worker.js`:

```bash
git push origin main
ssh -i /Users/osx/Documents/pems/LBR.pem ubuntu@54.161.101.160 \
  'cd /var/www/email-tracking-service && git pull --ff-only origin main && pm2 restart email-tracking-service --update-env'
```

Use the full deploy script only when migrations, dependencies, or the worker need updating.

## Gamers Profile

For Gamers Unite / OXXO DOJO campaigns, use the SES configuration from:

```text
/Users/osx/Documents/LBR/enviar-correo/.env.gamers
```

Do not copy credentials into documentation, commits, or chat responses. The platform stores the SES credentials in the Gamers SES profile encrypted at rest.

## S3 Assets For Gamers

The required AWS CLI profile for Gamers visual assets is:

```text
AWS_PROFILE=lbr
AWS_REGION=us-east-1
S3_BUCKET=lbr-email-campaign-assets-636754203042
```

Use only the exact `lbr` profile. Do not use `default`, `tgc`, `pop-lbr`, `maruchan-aws`, or any other profile for Gamers assets.

Example upload:

```bash
AWS_PROFILE=lbr aws s3 cp \
  /absolute/path/to/image.jpg \
  s3://lbr-email-campaign-assets-636754203042/dojo-2026/image.jpg \
  --region us-east-1 \
  --content-type image/jpeg
```

The corresponding public asset URL is normally:

```text
https://lbr-email-campaign-assets-636754203042.s3.us-east-1.amazonaws.com/dojo-2026/image.jpg
```

Use public S3 URLs in email HTML. Do not embed local image paths or WebP assets in email campaigns. Prefer JPG for broad client compatibility. Keep object names lowercase, without spaces, and grouped by campaign.

Before creating a template, verify a public URL with a normal `GET` request that returns `200 OK`.

## Campaign Workflow

1. Create or select the Gamers client and audience.
2. Upload the visual assets to the dedicated campaign-assets bucket with `lbr`.
3. Create a versioned template with table-based HTML, inline styles, descriptive image `alt` text, and image links where required.
4. Create the campaign as a draft, selecting client, audience, template version, and SES profile.
5. Send a test to the intended test address.
6. Inspect the received email and approve the campaign.
7. Start the audience send only after approval.
8. Monitor `Campañas > Historial` for sent, pending, failed, and progress counts.

Never start a mass send without a successful approved test.

## Tracking

Each campaign recipient gets an individual tracking link and an automatically appended open pixel. The delivery worker records `pending`, `sending`, `sent`, or `failed` in `campaign_recipients` along with `sent_at` and provider message ID.

The tracking page can filter to one campaign and to recipients with at least one open. Historic links created before the campaign platform may not have delivery status or an exact send time; display those as unavailable rather than inventing data.

Open tracking is a signal, not a guarantee: image blocking and privacy proxies affect the metric.

## Active Delivery Safety

- Delivery jobs live in `send_jobs`; recipients live in `campaign_recipients`.
- If a worker gets stuck, inspect the job and recipient status before requeueing it.
- Requeue the existing job; do not create a second job for the same campaign.
- Change `rate_per_second` only with explicit approval and within the actual SES quota.
- The Gamers IAM user currently does not have `ses:GetAccount`, so quota cannot be queried from the application credentials. Treat rate increases conservatively.

## Reference Source

The original manual operating procedure is documented in:

```text
/Users/osx/Documents/LBR/enviar-correo/PROJECT_OVERVIEW.md
```

This platform document supersedes it only for the web platform's runtime behavior; retain its email compatibility rules, test-before-send rule, and S3 asset discipline.
