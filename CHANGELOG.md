# Changelog

## Unreleased

Breaking 0.4.0 reshape. Placement data and sidecar configuration are split:
`EmbedRequest` is a placement value object; `SsrClient` is built once and
shared by `Renderer` and `SsrPublish`. `render()` returns `RenderedEmbed`
(the HTML-only method is gone). `SsrPublish::purge()` replaces
`afterFeatureSourcePublish()` and returns `PurgeResult`.

- No implicit `$_SERVER` / `getenv` / `config` key fallbacks. `config` is
  opaque; the library still writes documented v1 option keys over it.
- Share params (`feature`, `module` by default) whitelist `requestUrl` for
  the cache key, sidecar payload, and pageMeta gate.
- `psr/log` and `psr/simple-cache` are the only runtime dependencies.
  Optional `Psr16SsrResultCache`. Cache `set()` takes a TTL (default 3600 s).
- `SsrTransport::send()` returns raw HTTP. The client owns the v1 contract.
- `RenderedEmbed` exposes `ssr` / `ssrReason` / `ssrDurationMs` and fragment
  parts (`stylesheetHtml`, `preloadHtml`, `containerHtml`, `bootScriptHtml`).
- Validate `preset`, `containerId`, `requestId`, `assetVersion`. Forward
  `locale` / `deviceClass`. Optional `scriptNonce`. JS strings use
  `json_encode` + `JSON_HEX_*`.
- Cache before breaker. Breaker counts only connect / timeout / 5xx.
- v1 HTML must start with `<[A-Za-z]` and match `containerId`. JSON only,
  BOM stripped, response and state size caps. `curl_close()` removed.
- CSS `?v=`, `modulepreload`, transport protocol / `Expect` / no-follow
  hardening. `health()` and `warm()`. `Testing\FakeSsrTransport`.
- PHPStan at max, `composer validate --strict`, `--prefer-lowest` CI,
  `failOnDeprecation`. `SECURITY.md`.
- `SsrClient::ogImage(EmbedRequest)` fetches a place's Open Graph card from
  sidecar `POST /v1/og` (`@mapsight/ssr-sidecar` 0.2) with the same body as
  the render, for the host's own public OG endpoint: `SsrOgImage`
  (`contentType`, `body`) or null (no share param, breaker open, sidecar
  404 or error). `EmbedRequest::$ogImageEndpoint` forwards that endpoint as
  `options.ogImageEndpoint`, so the sidecar links
  `{endpoint}?feature=…&module=…&src=…` as `og:image` of a place; it is
  part of `SsrCacheKey`.
- Streams fallback reads the response headers from the stream metadata
  (`stream_get_meta_data()`), not `$http_response_header` (deprecated in
  PHP 8.5) or `$GLOBALS` (empty there). One code path for PHP 8.2–8.5.
- `EmbedRequest::$inlineScript`: `false` renders a JSON data block
  (`RenderedEmbed::$dataBlockHtml`) and the host's `boot.js` instead of the
  inline script, for pages with a strict Content Security Policy. The default
  output is unchanged.
- `scriptNonce` also covers the `modulepreload` links. Policies that only
  accept nonces blocked them before.

## 0.3.3 — 2026-11-03

Read the guaranteed stream timeout metadata flag directly, keeping the OG
transport compatible with strict static analysis. Runtime behavior is unchanged.

## 0.3.2 — 2026-11-03

Open Graph cards from the sidecar (`POST /v1/og`, `@mapsight/ssr-sidecar`
0.2) for the host's own public OG endpoint. No change for hosts that do not
use it.

- `SsrOgImageClient::fetch(EmbedRequest)` posts the placement's render
  payload to `{ssrUrl}/v1/og` and returns `SsrOgImage` (`contentType`,
  `body`), or null when `ssrUrl` is unset, the request URL has no
  `?feature=` / `?module=`, the breaker is open, or the sidecar has no card
  (404) or fails. Serve the static card then. Transport:
  `SsrOgImageTransport` / `NativeSsrOgImageTransport` (cURL, else streams).
- `EmbedRequest::$ogImageEndpoint` (explicit field, else
  `config.ogImageEndpoint`, else env `MAPSIGHT_OG_IMAGE_ENDPOINT`): the
  absolute URL of that endpoint, forwarded as `options.ogImageEndpoint`. The
  sidecar then links `{endpoint}?feature=…&module=…&src=…` as the
  `og:image` of a place. Part of `SsrCacheKey`.
- Internal `SsrRequestPayload` builds the v1 body and headers for both the
  renderer and the card client, so they resolve the same place.
- The card transport rejects redirects, non-image or empty responses and
  images larger than 4 MiB. Requests retain the 256 KiB body cap.

## 0.3.1 — 2026-10-29

PHP 8.5 deprecation fixes for the 0.3 line. No API change.

- `NativeSsrTransport` and `NativeSsrPurgeTransport` no longer call
  `curl_close()` (deprecated in PHP 8.5, no effect since 8.0). It was logged
  on every cURL render and purge.
- The streams fallback reads the response headers from
  `stream_get_meta_data()`, not `$http_response_header` (deprecated in
  PHP 8.5).
- Tests cover both transports over cURL and streams and fail on
  deprecations.

## 0.3.0 — 2026-09-12

First public Packagist release. Composer name is `mapsight/embed` (MIT).
Namespace `OpenMapsight\` is unchanged. The library is the embed protocol
only: fail-open is an empty mount container. Preset chrome and page wrappers
are host-owned.

## 0.2.0 — 2026-09-02

Same public `EmbedRequest` / `Renderer` API. Host-specific legacy boot,
map-link env, and placements stay in the consuming host package.
`renderDocument()` applies sidecar `pageMeta` when `?feature=` or
`?module=` is on the request URL.
