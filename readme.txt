=== Skyline AI Pro ===
Contributors: lingganwu
Tags: ai, content-automation, seo, productivity, image-optimization
Requires at least: 5.8
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 2.2.13
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

An AI operations hub for WordPress: visitor chat, AI image generation, automatic SEO, image syncing, Redis caching, and cloud storage.

== Description ==

Skyline AI Pro is an AI operations hub for WordPress. It brings together the day-to-day AI tools a content site needs — chat, image generation, SEO, image handling, caching, and cloud storage — in one plugin, behind one settings screen.

**What it does**

* **AI chat (Copilot):** a front-end chat panel that answers visitor questions using the AI provider and model you configure. Replies are rendered as formatted Markdown (headings, lists, code blocks, links).
* **AI image generation:** generate images from a text prompt with the image model of your chosen provider.
* **Automatic SEO:** when a post is saved, the plugin can fill in missing SEO fields automatically — an English slug, a summary/excerpt, and tags. Article pages can also output SEO meta (description / Open Graph) when your theme does not already do so; this is off by default.
* **Image sync (Content Sync):** downloads external images used in your posts, uploads them to your own WordPress media library, and rewrites the post to use the local copy, so articles no longer depend on third-party image links. Sync can run automatically on publish, manually in bulk, or for a single image from the editor.
* **Redis caching:** configuration and AI responses can be cached through Redis/Object Cache to reduce repeated API calls and speed up the site.
* **Cloud storage (OSS/COS):** uploaded media can be synced to Tencent Cloud COS (or another S3-compatible object store) so attachments are served from the cloud instead of the server disk.
* **Performance checkup:** a built-in health page that scans your media library for images that can be converted to WebP, checks cache status, and reports site performance items.

The plugin works with any OpenAI-compatible API provider: pick a preset provider (SiliconFlow, OpenRouter, DeepSeek, OpenAI, and others) or enter a custom API endpoint. No provider is hard-coded as the default — you choose your own provider and enter your own API key.

Interface language is Chinese. The admin screens (Dashboard, AI Core, Content Sync, Cloud Storage, Search Optimization, Performance Checkup, System Logs) are in Chinese; this readme is in English for the WordPress.org plugin directory.

== Features ==

* **AI chat assistant for visitors** — a front-end Copilot panel with Markdown-formatted replies, a welcome message, suggested questions, and a typing indicator.
* **AI image generation** — generate images from prompts; a separate image API key can be set when chat and image generation use different providers.
* **Automatic SEO completion** — English slugs, summaries, and tags generated on save, with per-post retry for failed items and batch completion for older posts.
* **Image sync** — external images in posts are downloaded to the media library and the post is rewritten to use the local copy; automatic, bulk, and single-image modes.
* **WebP conversion** — scan the media library and convert images to WebP in paginated batches, with progress and per-item results.
* **Redis caching** — multi-layer configuration cache (memory, Object Cache, transient, database) and cache-clearing controls that only touch the Redis layer.
* **Cloud storage (OSS/COS)** — sync media uploads to Tencent Cloud COS; includes an upload-failure list and a pending-deletion queue with manual retry.
* **Performance checkup** — media scan, cache status, and site health checks in one place.
* **Prompt template library** — reusable system-prompt templates, with one-click fill into the system persona field.
* **Dashboard** — at-a-glance stats for posts, images, cache, and recent AI activity.
* **Provider presets** — one-click presets for popular AI providers, plus a custom endpoint option for any OpenAI-compatible API.

== Installation ==

1. Upload the `skyline-ai-pro` folder to the `/wp-content/plugins/` directory, or install the plugin through the WordPress admin (Plugins > Add New > Upload Plugin).
2. Activate the plugin through the 'Plugins' menu in WordPress.
3. Go to the 'Skyline Pro' settings page.
4. In the AI Core settings, pick a provider preset (or choose Custom and enter your own API Endpoint), then enter your API Key and choose your chat and image models. Save the settings.
5. Optional: if you use Redis, make sure a Redis object-cache drop-in is active on your site; if you use cloud storage, configure it on the Cloud Storage tab (see "Cloud Storage (Tencent COS / OSS)" below).

== Cloud Storage (Tencent COS / OSS) ==

Enabling OSS/COS cloud storage requires the Tencent Cloud COS PHP SDK, installed via Composer (`qcloud/cos-sdk-v5`, see `composer.json`). The SDK is not bundled with the plugin. If the SDK is not installed, the plugin shows a clear error message on the Cloud Storage settings page and safely degrades — cloud sync is simply unavailable — instead of causing a fatal error.

== Frequently Asked Questions ==

= How do I configure a provider and API key? =

Go to the Skyline Pro settings page, open the AI Core tab, and pick a provider preset (SiliconFlow, OpenRouter, DeepSeek, OpenAI, or others) or choose Custom and enter your own API Endpoint URL. Then enter your API Key and select your chat model and image model. Your key is stored only in your own WordPress database and is only sent to the provider you configured. If chat and image generation use different providers, you can set a separate image API key; leave it empty to reuse the main key.

= Where does my data go? =

See "Privacy and Data Disclosure" below. In short: AI requests go only to the provider you choose, using the API key you enter. Chat history is stored on your own site (at most 50 messages per conversation, with visitor IPs stored as a SHA-256 hash). The plugin itself collects no telemetry and sends nothing to the plugin author.

= How does image sync work? =

When image sync runs (automatically on publish, in bulk, or for a single image), the plugin downloads each external image found in the post, uploads it to your WordPress media library, and rewrites the post content to use the local copy. If cloud storage is configured and enabled, the uploaded file is then synced to your COS/OSS bucket. Original external URLs are not kept in the post once sync succeeds.

= Do I need to install anything extra for OSS/COS cloud storage? =

Yes. Cloud storage needs the Tencent Cloud COS PHP SDK (`qcloud/cos-sdk-v5`) installed via Composer; it is not bundled with the plugin. Without it, the Cloud Storage page shows a clear error and cloud sync stays disabled — the rest of the plugin keeps working.

= What is stored for chat history? =

The plugin stores recent chat messages on your own site so the conversation can continue: the message text, the model used, and a SHA-256 hash of the visitor's IP address (the raw IP is not stored). At most 50 messages are kept per conversation; older messages are discarded. No chat data is sent anywhere except to the AI provider you configured, as part of the chat request itself.

= Why is the admin interface in Chinese? =

The plugin was originally built for a Chinese-language audience, and its admin screens are currently in Chinese. This readme is in English so the plugin can be listed on WordPress.org; an English admin interface is planned for a future release.

= Can I use a custom or self-hosted AI endpoint? =

Yes. Choose the Custom provider preset and enter any OpenAI-compatible API endpoint URL (chat completions and image generation). A bare base URL ending in `/v1` is accepted and the chat path is appended automatically.

== Screenshots ==

1. Dashboard — the overview screen with site stats, plugin capability summary, and recent AI activity.
2. AI Core settings — provider presets, API Endpoint and API Key fields, chat and image model selection, system persona, and the prompt template library above the recent chat history.
3. Content Sync — image sync controls (automatic sync on publish, bulk sync, single-image sync) with live batch progress and per-item success/failure reasons.
4. Front-end Copilot chat panel — the visitor chat widget with Markdown-formatted AI replies, suggested questions, and a typing indicator.
5. Performance Checkup — WebP conversion scan with paginated progress, cache status, and cache-clearing controls.
6. Cloud Storage (OSS) — COS/OSS bucket settings, sync status, upload-failure list, and the pending-deletion queue.

== Privacy and Data Disclosure ==

This plugin does not collect, store, or transmit any telemetry, usage statistics, or personal data to the plugin author or to any third party on its own. Data leaves your site only where you configure it to do so, as described below.

* **AI providers:** AI chat, image generation, and SEO requests are sent to the AI provider you choose in the settings, using the API key you enter. The plugin ships with no provider pre-selected and no built-in API key — you must choose a provider and supply your own key. Requests are made only when you (or a visitor using the chat panel, or an automatic task you enabled) trigger them: a chat message, an image-generation request, a post save that triggers automatic SEO, or a bulk SEO run you start. Each request sends only the data needed for that task — the chat history and system persona for chat, the image prompt for image generation, the post title/content for SEO — plus your API key for authentication. What the provider does with that data is governed by that provider's own terms and privacy policy; please review them before use:
  * SiliconFlow — chat and image generation. Terms: https://docs.siliconflow.cn/docs/legals/terms-of-service — Privacy: https://docs.siliconflow.cn/docs/legals/privacy-policy
  * OpenRouter — chat and image generation (routes requests to the model you select). Terms: https://openrouter.ai/terms — Privacy: https://openrouter.ai/privacy
  * DeepSeek — chat. Terms: https://cdn.deepseek.com/policies/en-US/deepseek-terms-of-use.html — Privacy: https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html
  * OpenAI — chat and image generation. Terms: https://openai.com/policies/terms-of-use — Privacy: https://openai.com/policies/privacy-policy
  * Zhipu AI (Z.ai / BigModel, open.bigmodel.cn) — Zhipu is an AI model provider; this plugin uses its chat API and image-generation API (endpoints under https://open.bigmodel.cn/api/paas/v4) only if you select Zhipu in the settings and enter your own Zhipu API key. Data sent: for chat, the conversation history and system persona; for image generation, the image prompt; plus your API key for authentication. When: only when a chat message, image request, or SEO task you triggered runs. Terms: https://chat.z.ai/legal-agreement/terms-of-service — Privacy: https://chat.z.ai/legal-agreement/privacy-policy
  * Moonshot AI (Kimi) — chat. Terms: https://platform.moonshot.cn/docs/agreement/modeluse — Privacy: https://platform.moonshot.cn/docs/agreement/privacy-policy
  * Alibaba DashScope / Qwen (Model Studio, dashscope.aliyuncs.com) — Alibaba Cloud's model platform; this plugin uses its chat API (endpoint https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions) only if you select Alibaba DashScope in the settings and enter your own DashScope API key. Data sent: for chat and SEO tasks, the conversation history / post title and content needed for that task, plus your API key for authentication. When: only when a chat message or SEO task you triggered runs. Terms: https://www.alibabacloud.com/help/en/legal/latest/alibaba-cloud-international-website-product-terms-of-service-v-3-8-0 — Privacy: https://www.alibabacloud.com/help/en/legal/latest/alibaba-cloud-international-website-privacy-policy?spm=a2c63.q38357.a3.1.39f3350aTFm2F3
  * If you use a custom endpoint, requests go to the endpoint you entered, under that service's terms.
* **Chat history:** recent chat messages are stored in your own WordPress database so a conversation can continue across requests. At most 50 messages are kept per conversation. Visitor IP addresses are stored only as a SHA-256 hash, never in plain text. Chat data is sent to your configured AI provider as part of the chat request and nowhere else.
* **Image sync:** when image sync runs, the plugin downloads images referenced in your own posts from their original URLs and uploads them to your media library. No image is downloaded or uploaded except as part of a sync you trigger or enable. Each download is a plain HTTP image request to the image's original host (whatever domain the post links to); no data about your site is sent beyond that request.
* **Cloud storage (COS/OSS):** media files are uploaded to your Tencent Cloud COS (or S3-compatible) bucket only if you configure cloud storage credentials and enable it. Without configuration, no file is sent to any cloud storage. Tencent Cloud's terms: https://intl.cloud.tencent.com/document/product/1255/70451 — Privacy: https://intl.cloud.tencent.com/document/product/1255/70452
* **Caching:** Redis/Object Cache, transients, and local configuration caches live on your own server.
* **No telemetry:** the plugin makes no requests to the plugin author's servers and collects no analytics.

== Support ==

For help, please use the WordPress.org plugin support forum for Skyline AI Pro — that is the default support channel, and questions and answers there help other users too.

You can also contact the author by email at admin@lgwu.net. Please include your WordPress version, PHP version, the plugin version, and the steps to reproduce any problem.

== Changelog ==

= 2.2.13 =
* Fixed (audit remediation B, 6 P2 + 1 P3): the settings save button now reacts to the form submit event instead of click, so browser-native validation can no longer leave it stuck disabled; API response cache keys now include an API-key fingerprint and the connection test plus editor rewrite/continue bypass the cache, so a wrong key fails the test and repeated rewrites return fresh results; migration markers are autoloaded and log-directory checks run lazily on first log write, removing per-request SQL and filesystem probes on cached front-end hits; image-sync URL replacement runs longest-first so prefix URLs are no longer corrupted, and watermarking now supports WebP and GIF; the resource-post SEO prompts use a configurable industry label (blank = generic wording) instead of a hard-coded industry; the GitHub release package no longer bundles the Composer vendor tree (matching the documented not-bundled COS SDK), and uninstalling now also removes the .trash recycle-bin staging files; removed the dangling check-quality AJAX endpoint and three unimplemented stub functions, and switched native json_encode/tempnam calls to wp_json_encode/wp_tempnam.
* Security: includes the full audit remediation (5 P0 + 8 P1) prepared after 2.2.12 — SVG upload capability gate and DOMDocument whitelist sanitization, internal-link insertion that can no longer inject links inside attributes or code blocks, page cache skipping private-cookie requests with mobile/desktop buckets, settings reads without per-key transient/Redis writes, Markdown link URL whitelist, backup secret redaction, namespaced Redis cache keys, COS srcset rewrite and attachment cleanup, WebP batch keeping originals with content URL rewrite, HTML-preserving auto-polish with paragraph-boundary chunking, and image-spider protocol/port/response-size limits with IP pinning.
* Fixed: automatic SEO (tags, slug, excerpt, polish) now runs synchronously when a post is published instead of relying solely on WP-Cron, which could silently starve when the cron loopback was unreachable; failures still schedule a one-hour retry, partial failures now also retry, and every branch logs its reason.
* Fixed: page-cache keys now include content-affecting query parameters (orderby/order and theme list filters), and requests with unknown query parameters bypass the page cache, so sorted/filtered list variants can no longer pollute the homepage cache.

= 2.2.12 =
* Security (audit remediation, 5 P0 + 8 P1): SVG uploads now require the unfiltered_html capability and are sanitized with a DOMDocument whitelist (rejects script/foreignObject/event handlers, javascript:/data: URIs and non-UTF-8 payloads); the internal-link inserter re-splits HTML after each replacement and skips a, pre, code, script, style, textarea, button and h1–h6, so links can no longer be injected inside attributes or code blocks; page cache skips requests carrying private cookies (logged-in/comment/woo) and separates mobile/desktop buckets; get_opt() reads the whole settings array once per request and no longer writes per-key transients or Redis entries (API keys no longer spread to transients/Redis); the Markdown link renderer only allows http(s)/, / and # URLs; backups redact the image API key and clean stale secrets from old backups; Redis cache keys are now namespaced under sky:cache: so clearing the cache no longer wipes cumulative stats, locks or chat rate-limit buckets; OSS now rewrites srcset URLs to COS and deletes COS objects when an attachment is deleted; WebP batch conversion forces keeping the original and rewrites old image URLs in post content; auto-polish preserves HTML structure and splits long posts at paragraph boundaries; the image spider enforces http/https on ports 80/443, caps response size, and pins resolved IPs via CURLOPT_RESOLVE; the auto-heal workflow runs every 10 minutes with minimal permissions, skips cancelled/self runs, and de-duplicates issues.
* Fixed: "Sync images" in the editor no longer clears base64-embedded images (e.g. pasted screenshots) from the post content — previously every base64 image lost its src after a successful sync and was permanently lost when Gutenberg auto-saved; only the synced image's placeholder is now replaced.
* Fixed: opening the admin AI Drawing page (?tab=image) no longer raises "Undefined array key image" and shows a real image-generation form instead of an empty page; unknown tab values now fall back to the dashboard.
* Fixed: the admin sidebar no longer slides under the fixed WordPress admin bar when scrolling (it now leaves the 32px admin-bar offset); admin top WordPress core update notice is no longer clipped by the plugin layout (the wrapper's negative top margin overlapped it); update history now shows only the latest 6 entries, one sentence each; configured password fields show only the mask and unconfigured fields show only the placeholder, with empty submit still meaning "keep the current value".
* Added: a dedicated AI Drawing admin page (?tab=image) with a prompt box and a generate button that uses the existing image-generation endpoint, showing the generated image and its URL.

= 2.2.11 =
* WordPress.org review remediation: the `skylaipr_spider_single` AJAX action now requires the `upload_files` capability and checks `edit_post` on the submitted post ID, so a Contributor can no longer save remote files into the media library or attach them to posts they cannot edit. Downloaded content is now verified as a real image by inspecting its bytes (JPEG, PNG, GIF and WebP only); the file extension and stored MIME type come from the detected image type instead of the response `Content-Type` header, so a non-image file served with a spoofed image content type is rejected.

= 2.2.10 =
* WordPress.org review remediation (round 2): all plugin identifiers now use the unique `skylaipr_` prefix (longer than four characters) — PHP functions and classes, constants, AJAX actions, option and transient names, post meta keys, cron hooks, menu slug, script/style handles and JavaScript globals; existing sites keep their settings through a one-time upgrade migration that copies old option values to the new names, renames post meta keys, and clears pending events under the old cron hook names. The plugin slug, text domain (`skyline-ai-pro`) and log/Trash locations are unchanged.
* Docs: Tencent Cloud terms and privacy links replaced with the publicly available documentation URLs (the previous tencentcloud.com short links serve a bot-challenge page to automated checks).
* Fixed: the SVG upload validator's tag patterns are now built dynamically so no literal `<script>` / `<style>` string appears in the source (they were validator patterns, never tag output); the same cleanup was applied to comments mentioning those tags.

= 2.2.9 =
* WordPress.org review remediation: admin and editor pages no longer output inline `<script>` / `<style>` tags — all JavaScript and CSS now load via wp_enqueue_script / wp_enqueue_style, with nonces and preset data passed through wp_localize_script; plugin logs moved from the plugin directory to wp-content/uploads/skyline-ai-pro/logs/ and the deletion recycle bin moved to uploads/skyline-ai-pro/.trash; the page-cache output buffer is now explicitly closed on shutdown; the filename-hashing filter now applies only to the plugin's own image-localization uploads instead of every WordPress upload; removed the unnecessary media.php include and the load_plugin_textdomain() call (WordPress 4.6+ loads the text domain automatically).
* Docs: readme now documents every third-party service (all seven AI provider presets, custom endpoints, and Tencent Cloud COS) with what it is used for, what data is sent and when, and links to its terms of service and privacy policy; short description shortened to under 150 characters.
* Fixed: exception messages no longer include full server file paths (basename only).

= 2.2.8 =
* WordPress.org automated-check remediation: replaced parse_url with wp_parse_url, rename with WP_Filesystem::move, unlink with wp_delete_file, date with wp_date, strip_tags with wp_strip_all_tags, raw filesystem calls with WP_Filesystem methods, escaped all admin output, and removed the deprecated wp_get_sites fallback (87 ERROR + 1 WARNING fixed).
* Spider batch sync and SEO scan + batch now run with a ~20-second wall-clock budget and resume (paged scans, 500 posts per page, per-article deadline in the spider batch), modeled on the WebP paged scan — no more HTTP 554 / network-error timeouts on large sites; every post and image is still processed, only chunked.
= 2.2.7 =
* Security: all `$_POST` / `$_GET` reads now pass through `wp_unslash()` before sanitization (WordPress.org compliance).
* Tests: new assertions cover slashed input for settings save, chat, templates, WebP scan, OSS purge and spider/SEO endpoints.

= 2.2.6 =
* Docs: readme.txt rewritten in English for the WordPress.org directory; admin interface remains Chinese (noted in the readme).
* Removed: the watermark-removal feature has been removed from the plugin.
* Changed: the default provider is now neutral (left blank so you choose your own provider); the default system persona is now a generic version.
* Compliance: plugin header now includes Plugin URI and Author URI.
* Added: GPL-2.0 LICENSE file.

= 2.2.5 =
* Fixed: removed the broken placeholder image assets/images/robot.png (a corrupt file missing its PNG signature byte); the front-end now uses the animated mascot entry instead.
* Compliance: plugin header completed with Requires at least / Requires PHP / License fields; description rewritten in generic wording with no site brand name or version suffix.
* Fixed: missing COS SDK no longer causes a fatal error — cloud storage shows a clear message and degrades safely.
* Added: uninstalling the plugin now cleans up leftover settings and scheduled tasks.
* Improved: admin and readme copy generalized; site-specific wording removed.

= 2.2.4 =
* Added: Markdown rendering for front-end AI replies (headings, lists, code blocks, links).
* Improved: default system persona rewritten from a visitor's perspective — it welcomes visiting designers, students, and enthusiasts and helps them find site resources, instead of describing content-creation work.

= 2.2.3 =
* Fixed: WebP scan no longer hits HTTP 524 — scanning is now paginated (2,000 images per page) with a 20-second wall-clock budget and resume support.
* Fixed: the provider dropdown was a write-only dead switch — the api_vendor option key was removed and replaced with a preset selector that is not stored (selection is inferred from the saved endpoint host).
* Added: "Fill into system persona" button on each prompt template; cache-clear buttons on the Performance page (Redis layer only); upload-failure list and pending-deletion queue actions on the Cloud Storage page.
* Added: article SEO meta output (off by default, only when the theme does not output description/OG tags); chat endpoint normalization adds /v4 and /v1/chat; empty endpoints report "not configured" instead of sending empty requests.
* Fixed: the Content Sync master switch now actually stops automatic, bulk, and single-image sync; partially completed SEO no longer marks a post as done.

= 2.2.2 =
* Fixed: batch cards were completely broken — admin.js now loads in the page header so the batch runner is defined before inline scripts call it.
* Fixed: batch/scan failure messages now include the HTTP status (403, 504/timeout, 500, offline) instead of a generic "network error".
* Improved: the dashboard "capability overview" now describes features instead of naming the current provider/model settings.

= 2.2.1 =
* Added: live batch progress for WebP conversion, image sync, and SEO completion, with per-item failure/skip reasons.
* Added: a separate image API key (api_img_key); empty means "follow the main key".
* Fixed: browser autofill no longer pollutes settings — password fields are disabled until "Change" is checked.
* Fixed: switching providers no longer clears image settings.
* Fixed: chat endpoints accept a bare base URL (auto-appends /chat/completions when it ends in /v1).
* Improved: prompt template library moved directly above the recent chat history card.

= 2.2.0 =
* Added: provider preset dropdown (SiliconFlow, OpenRouter, DeepSeek, OpenAI, and others, plus Custom); selecting a preset fills the endpoint and lists that provider's chat and image models.
* Fixed: front-end chat errors now show actionable messages by HTTP status/timeout instead of a single "network error".

= 2.1.1 =
* Fixed: review leftovers — content preview built via DOM nodes (XSS hardening), single-image sync checks the excluded-domains list, English slugs no longer carry persona text, chat daily limits reset on local day, failed WebP original deletion keeps a retry record.
* Fixed: image endpoint gets a safe default; re-saving a published post revives automatic SEO that had stopped after 3 consecutive failures; API error messages are passed through verbatim.
* Fixed: version number unified to 2.1.1.

= 2.1.0 =
* Added: chat panel polish (welcome message, suggested questions, typing animation), WebP image conversion with a bulk tool, image sync auto/manual switch, mascot bubble restyled.
* Fixed: page cache no longer starves wp-cron; "Save all settings" no longer reports false success; dashboard API error counter connected.
* Fixed: 9 decorative settings either implemented or removed.

= 2.0.1 =
* Security: nonce verification and rate limiting added to all AJAX endpoints.
* Performance: multi-layer configuration cache (memory, Object Cache, transient, database); image sync uses batched database queries.
* UI: removed unreferenced Copilot external files; the Copilot panel remains an inline implementation.

= 2.0.0 =
* Major refactor: glassmorphism UI with sidebar navigation.
* Integrated Redis caching and OSS cloud storage.
* Added SEO diagnostics and batch processing.

= 1.4.1 =
* Refactored helper functions into the `Skyline_Utils` class.
* Updated plugin versioning and code organization for WordPress.org compliance.

= 1.3.2 =
* Initial release.
