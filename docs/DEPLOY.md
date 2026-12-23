# Deployment

How the live version at [warmword.pages.dev](https://warmword.pages.dev) is hosted.

- **Frontend & Edge Proxy:** Hosted on **Cloudflare Pages** (`web/`), paired with a same-origin Cloudflare Pages Function (`functions/api/[[path]].js`) that proxies `/api/*` to the backend, keeping `HttpOnly` session/guest cookies first-party (`SameSite=Lax`) and preserving a strict `connect-src 'self'` CSP.
- **Application Server:** Multi-stage **Docker** (`Dockerfile`, `render.yaml`) running the Kotlin + Spring Boot 4.2 fat JAR in **Frankfurt (`eu-central-1`)**, tuned for low-memory containers (`~318 MB` RSS with SerialGC and deduplicated alias strings).
- **Database:** Managed **PostgreSQL 17** in **Frankfurt (`eu-central-1`)** via Supavisor IPv4 Session Pooler (`prepareThreshold=0`), Flyway migrations (`V1__init.sql`), and Row-Level Security enabled on all `public` tables with public Data API access revoked (configured manually in the Supabase dashboard; it is **not** part of the Flyway migrations, so a fresh database does not get it automatically).
- **Proxy secret (recommended):** set the same random value as `WARMWORD_PROXY_SECRET` on Cloudflare Pages **first**, then on Render. The API then refuses direct calls to its `onrender.com` URL and rate-limits by the real player IP (without it, all players can share Cloudflare's Worker egress IP in one rate-limit bucket).
