# AWS CloudFront + S3

## What they are

### Amazon S3 (Simple Storage Service)

S3 is AWS's object storage service. It stores arbitrary files (objects) in named buckets. There is no file system — each object has a key (its path) and a value (its bytes). S3 is used when you need to store and retrieve files reliably and cheaply at any scale.

S3 can host static websites directly — but for a production application, it is paired with CloudFront to add CDN behaviour.

### Amazon CloudFront

CloudFront is AWS's Content Delivery Network (CDN). It caches content from an origin (S3, a Load Balancer, or any HTTP server) at more than 550 edge locations worldwide. Requests from users are served from the nearest edge location rather than the origin — reducing latency, reducing load on the origin, and providing DDoS protection via AWS Shield.

For a Vite SPA, the deployment pattern is:
1. `vite build` produces a `dist/` directory of static HTML, JS, and CSS files.
2. The `dist/` contents are uploaded to an S3 bucket.
3. CloudFront sits in front of the S3 bucket, serving cached files globally.
4. A CloudFront function or origin path configuration ensures all routes serve `index.html` (so the React SPA's client-side router handles routing).

CloudFront also terminates TLS, serves custom domains, and handles URL rewrites.

## Useful links

- [CloudFront documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [S3 documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Hosting a single-page application on CloudFront + S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
- [CloudFront pricing](https://aws.amazon.com/cloudfront/pricing/)
- [S3 pricing](https://aws.amazon.com/s3/pricing/)
- [CloudFront Functions (lightweight edge logic)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cloudfront-functions.html)

## How it applies to PushBackLog

**Product app (`pushbacklog.app`)**: the React + Vite SPA is built to a static bundle and served via CloudFront + S3. CloudFront handles the custom domain, TLS certificate (via ACM), caching with cache-busting on deploy (content-hashed filenames), and the SPA fallback (all paths → `index.html`).

**Marketing site (`pushbacklog.com`)**: same pattern — a statically generated site (Astro or Next.js static export) deployed to S3 + CloudFront. Separate bucket and CloudFront distribution from the app.

**Run log archival**: completed autopilot run logs (raw output from the Fargate agent) are stored in a private S3 bucket, one object per run. The API generates pre-signed S3 URLs for the frontend to fetch log content directly from S3 — the API doesn't proxy large log files.

**Client file uploads (future)**: if users need to upload files (e.g. context attachments for backlog items), presigned S3 upload URLs allow the browser to upload directly to S3 without routing the file through the API server.

**Deployment via SST**: SST's `StaticSite` construct handles the S3 bucket, CloudFront distribution, cache invalidation on deploy, and custom domain configuration as a single IaC resource.
