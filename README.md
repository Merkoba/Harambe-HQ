# Harambe

**A fast, self-hosted file-uploading and media-sharing platform built for longevity, control, and character.**

Harambe combines a casual, approachable interface with a deeply engineered, production-hardened backend. Powered by a lightweight **Python (Flask), vanilla JavaScript, SQLite (WAL), and Redis** stack—with zero frontend build bloat—it turns any server into a rich, responsive home for sharing media, code, links, archives, and discussions.

By design, Harambe enforces a strict **single-file policy**: every post holds either one file or none. When multiple files are uploaded together, they are automatically bundled into a single `.zip` archive (unless a multi-file media conversion is chosen), keeping every link clean, predictable, and effortless to share.

> **Looking to run Harambe for your community, team, or organization?** Harambe is proprietary software available for commercial and private self-hosting licenses. See [Licensing & Business Inquiries](#licensing--business-inquiries) below to get in touch.

---

## Why Harambe?

Most self-hosted uploaders force a tradeoff: either a barebones script that dumps raw files into a directory, or a bloated enterprise web app buried under gigabytes of JavaScript dependencies and brittle microservices.

Harambe takes a different path:

- **Full ownership, zero third-party tracking** — Self-hosted media, self-hosted CAPTCHAs, local SQLite + Redis storage, and no external trackers or cloud lock-in.
- **Rich native playback & interaction** — Custom video player, Web Audio effects, syntax-highlighted code, Ruffle Flash emulation, browsable archives, instant previews, and live reactions out of the box.
- **Built like serious software** — Strictly type-checked, thoroughly tested, hot-reloadable, and thoughtfully organized so it is easy to operate, audit, and customize for years to come.

---

## Key Features

### Supported Embeds & Post Types

Harambe renders rich, native in-browser embeds across a wide spectrum of formats:

- **Images** — Smooth viewing with interactive rotation and resizing right on the post page
- **Video (Custom Perfect Video Player)** — Ships with a purpose-built HTML5 video player engineered so you never seek by accident: a full-width seekbar cleanly separated from the transport cluster, quick skip buttons, precision volume controls (click, drag, or scroll with remembered volume), and crisp VFD/LCD time readouts
- **Audio** — Native playback paired with interactive Web Audio controls
- **Text & Code Files** — Full syntax highlighting powered by the Ace editor, plus a built-in **multi-file Pastebin** right on the upload page
- **PDF Documents** — Embedded directly in the browser
- **Markdown** — Rendered cleanly for notes, guides, and formatted posts
- **Discussions (Talk Posts)** — Text-only posts with titles and descriptions
- **URL Previews & YouTube Embeds** — Automatic page title, description, and thumbnail fetching, with native YouTube playback
- **Flash Files (`.swf`)** — Playable directly in modern browsers via vendored Ruffle
- **Archives** — Server-side inspection via `libarchive` providing browsable file listings and sizes for `.zip`, `.tar.*`, `.7z`, `.rar`, and more

### Browsing, Discovery & Instant Previews

Exploring hosted content goes well beyond static file lists. Harambe provides searchable, sortable, and filterable catalogs for both posts and reactions, alongside **Fresh**, **Random**, and **Next** navigation (all filterable by media type) and randomized overview rolls.

To keep browsing snappy, Harambe automatically generates lightweight **samples** for every post:

- Resized thumbnails for images and animated GIFs
- Midpoint frame captures for videos
- 10-second `.mp3` clips for audio
- Text excerpts for code and documents
- Contained file listings for archives, plus fetched thumbnails and summaries for links

Clicking any sample opens a floating preview you can step through with your keyboard before ever opening the full post.

### Reactions & Live Updates

Visitors with permission can react to posts using a catalog of **over 1,000 classic animated reaction icons** or full text messages. Post pages refresh quietly in the background so new reactions appear automatically without reloading, and both authors and administrators can edit or delete reactions at any time.

### Magic Conversions & In-Browser Media Commands

For authorized users, Harambe includes concurrency-controlled server-side media conversions (**Magic**) powered by `ffmpeg`. Directly during upload, users can:

- Convert images to `.jpg`, audio to `.mp3`, or video to `.mp4`
- Merge multiple audio tracks into a single album `.mp3`
- Combine an image and audio tracks into an `.mp4` video
- Assemble multiple images into an animated `.gif`

Once published, embedded media includes a `Cmd` toolbar for real-time in-browser manipulation:

- **Audio & Video Effects** — Adjust playback speed, pitch, reverb (low/mid/high), bass and treble boost/cut, fade in/out, jump to random timestamps, or rewind
- **Shareable Effect Links & Rendered Downloads** — Copy a post URL with your active playback effects encoded right into the link, or download the modified audio rendered directly from the browser
- **Images** — Rotate clockwise and counterclockwise without leaving the page

### Themes & Personalization

Harambe ships with **14 built-in light and dark themes** defined as simple TOML color palettes—making it trivial to add custom branded themes of your own. New visitors are greeted with an interactive onboarding guide and theme gallery where they can filter by tone, preview themes live across the entire interface, and save their preferred theme, font family, and font size per device.

---

## Security, Privacy & Administration

Harambe is built for real-world public and private deployments, with defense-in-depth controls baked into the core:

### Two-Factor Authentication (TOTP) & Secure Recovery

- **Standard TOTP 2FA** — Users can enable two-factor authentication from Settings using inline SVG QR codes compatible with any authenticator app (Aegis, Bitwarden, Google Authenticator, etc.)
- **One-Time Backup Codes** — Activation generates 8 single-use backup codes stored PBKDF2-hashed in SQLite, with one-click copy and download
- **Hardened Two-Step Login** — Short-lived Redis login challenges, guess limits, and replay protection per 30-second TOTP step prevent code reuse
- **Self-Service Password Recovery** — Backup-code recovery with anti-enumeration generic responses, automatic invalidation of all active sessions on reset, and built-in protection that blocks admin accounts from self-service resets
- **Frictionless API Uploads** — Authenticated API/CLI upload scripts continue working seamlessly without OTP prompts

### Zero-Tracking Self-Hosted CAPTCHAs

Rather than shipping user data to third-party CAPTCHA providers, Harambe generates its own Redis-backed **shape-selective sum CAPTCHAs** (*"Add the boxed numbers"* / *"Add the circled numbers"* mixed with plain and opposite-shape decoys) to defeat automated OCR and CV bots while staying fast for humans.

- Independently toggleable and tunable (target count, digit length, decoy count) across **five forms**: Login, Registration, Password Recovery, Contact, and Web Uploads
- On-demand, single-use (`GETDEL`), purpose-bound (puzzles cannot be replayed across different forms), and hot-reloadable at runtime

### Accounts, Permissions & Moderation

- **Flexible Access Control** — Require accounts to upload or browse, keep posts public or unlisted, toggle self-registration, and gate sign-ups behind invite codes
- **Granular Per-User Permissions** — Fine-grained controls for `reader`, `poster`, `lister`, `reacter`, `mage`, `apiuser`, and `admin`, plus per-user max file size, upload rate limits (RPM), and optional uploader **URL marks** to identify sources from filenames/links
- **Dedicated Admin Panel** — Manage posts, users (including OTP audit and lockout recovery), reactions, and a built-in **admin inbox** for user feedback and abuse reports
- **Automated Hygiene** — Automatic EXIF metadata stripping via `exiftool` (while preserving image orientation), SHA-256 duplicate prevention, optional hotlink protection, and automatic storage cleanup when post count or disk quota limits are reached

---

## Self-Hosting, Performance & Automation

Harambe is engineered to run lean, fast, and reliably on modest hardware:

- **Hot-Reloadable TOML Configuration** — Customize branding, default themes, banners, favicons, custom navigation links, CAPTCHA difficulty, storage limits, and permissions in `config.toml`. A debounced file watcher reloads changes live—no restart required.
- **Clean Static Overrides** — Drop custom Terms of Service, Privacy Policy, `robots.txt`, or custom HTML pages into a dedicated directory without modifying tracked source files.
- **Production-Ready Serving** — Supports Gunicorn + `systemd` behind Apache (`mod_xsendfile`, HTTP/2, gzip) or Nginx, offloading static assets and large media streams directly to the web server while Redis handles rate limiting and buffered view counters.
- **API & Desktop CLI Workflows** — Includes a configurable API upload endpoint supporting **HTTP Basic Auth** (validating credentials and per-user size quotas *before* buffering large uploads) alongside a ready-to-use CLI upload script (`upload.sh`) with prompt dialogs, multi-file pastebins, Magic conversions, and automatic clipboard copying on Xorg and Wayland.
- **Reproducible Tooling** — Ships with both standard Python `venv` setup scripts and a Nix flake (`flake.nix`) bundling all system and Python dependencies.

---

## Architecture & Codebase Quality

When you license Harambe, you are not inheriting a tangled black box or a fragile stack of abandoned packages. The codebase itself is one of Harambe's strongest assets:

- **Lean, Transparent Stack** — Built on just **12 pinned Python packages**, SQLite in WAL mode, Redis, Jinja2, and **100% vanilla JavaScript** with zero bundler, zero transpiler, and zero frontend framework churn. Every module is straightforward to read, audit, and debug.
- **Battle-Tested & Modular** — Refined across **2,300+ commits**, the backend is cleanly separated into focused domain modules (uploads, posts, Magic conversions, sample generation, users, OTP, reactions, contact/inbox, config, and database), mirrored by cleanly organized frontend scripts and stylesheets.
- **Strict Static Analysis & Linting** — Verified end-to-end with `ruff`, `mypy --strict`, and `pyright` on the Python backend, plus ESLint across the entire custom JavaScript codebase.
- **Comprehensive Isolated Test Suite** — Backed by **10 dedicated `pytest` modules (85 tests)** covering uploads, deduplication, auth and permissions, TOTP OTP and recovery, CAPTCHAs and inbox, admin moderation, file-serving security, input parsers, listings/navigation, reactions, and Magic job concurrency—running cleanly against isolated temporary storage and an in-memory Redis stand-in.
- **Engineered for Both Humans and Modern AI Workflows** — The repository is deliberately structured for fast onboarding and safe, high-velocity customization:
  - A living **`CODEBASE_MAP.txt`** indexes every backend module, all 57 HTTP routes, templates, frontend scripts, CSS files, tests, and scripts—giving engineers and AI coding agents instant architectural orientation without blind scanning.
  - A disciplined **`AGENTS.md`** specification establishes clear naming conventions, strict structural readability and vertical-spacing standards, documentation expectations, non-destructive verification pipelines, and clean upstream vendoring practices.
  - For licensees, this translates directly into **lower maintenance overhead, faster feature turnaround, and confident customization**—whether you extend Harambe in-house, with AI-assisted development, or directly with the author.

---

## Screenshots

Browse interface captures and theme previews right in this repository:

- [Assorted UI & Feature Screenshots](screenshots/assorted/)
- [Theme Showcase](screenshots/themes/)

---

## Licensing & Business Inquiries

Harambe is **proprietary software**, with licenses available for private and commercial self-hosting.

If you are interested in running Harambe—or want to explore how it can fit your project—reach out to discuss:

- **Self-hosting licenses** with access to the full, documented source codebase
- **Custom branding, themes, or feature development** tailored to your community or business
- **Deployment and setup assistance**

**Email:** contact@merkoba.com

---

## Issues

Please use this repository's issue tracker to report bugs or share feedback.
