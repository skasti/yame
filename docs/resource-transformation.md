# Resource transformation invariants

YAME's HTTP compatibility layer may transform upstream resources before sending them to a vintage client. The rules below document the invariants that keep routing, caching, validators and transformed representations consistent.

## Source and transformed representations are distinct

A fetched resource owns an immutable source representation: upstream status, headers and bytes as received after ordinary HTTP decoding. Transformations produce a separate client-facing representation.

Transformers must never mutate or replace the source representation. This lets later requests, cache validation and future transformation profiles reason about upstream state independently from the bytes emitted to Netscape.

## Upstream validators describe source state

`ETag` and `Last-Modified` remain upstream/source validators even when YAME emits a transformed representation. YAME deliberately preserves them through deterministic transforms.

Within one YAME process the transformation pipeline is treated as stable. Therefore, if an upstream resource reports the same validator (or returns `304 Not Modified`), YAME assumes the same source representation and consequently the same transformed representation for the same transformation profile.

Live transformer controls are an exception to the stable-profile assumption:
the TUI's HTTP handler marks HTML responses `Cache-Control: no-store` and omits
their source validators. It also suppresses upstream `If-None-Match` and
`If-Modified-Since` on GET and HEAD hops while live controls are active, so
browser-cached HTML from a previous switch combination cannot be reused through
a `304` response. Other methods retain their preconditions. Static handlers
retain the existing source-validator behavior.

Byte-specific metadata is different. `Content-Length`, content digests and encodings that no longer describe the emitted representation must be removed or regenerated after transformation.

## Cached 304 responses reuse transformed output

When a conditional fetch returns `304`, the source cache entry supplies the previously fetched body and the transformation cache may supply the previously generated client representation. YAME does not send a bodyless 304 upstream response through the ordinary body transform path as if it were a new representation.

## Resource graph lifetime and ownership

Resource graph knowledge is owned above the PPP session boundary and injected
into each HTTP compatibility proxy instance. Production components obtain it
from the lazy `YameRegistries.navigationResources(...)` access point. The
registry is created on first use and remains the same instance across serial
reconnects, PPP handler replacement, PPP generations, browser processes, cookie
sessions, and individual HTTP transactions. `NavigationResourceRegistry`
remains an ordinary instantiable class; isolated consumers and tests can create
and inject independent instances.

Resources are grouped under a graph rooted at their legacy host and effective
port. The graph is created on the first request for that host and port, and
revisiting any resource there reuses it while preserving the relationships YAME
has already discovered. Opening or closing Netscape, creating new TCP
connections, or reconnecting PPP must therefore not discard resource knowledge.

Resource graph knowledge is process-scoped but bounded. The production registry
uses the retention limits from the configuration supplied on its first access
(512 contexts, 1,024 nodes per context and 2,048 edges per context by default).
It uses least-recently-used eviction when the context limit is reached. Reusing
a root or one of its known resources refreshes its recency. Each context has a
separate hard node and edge bound so resource history can include ordinary
direct requests as well as discovered dependencies without allowing unbounded
growth. Prefetch scheduling and other speculative work should use their own,
stricter resource/concurrency/byte budgets rather than relying on these history
bounds.

Eviction is a capacity policy, not a browser/TCP/PPP lifetime boundary: closing
Netscape, opening new TCP flows, or reconnecting PPP never clears the registry.

The registry emits immutable ResourceGraphLifecycleEvent and
ResourceLifecycleEvent observations for graph and resource transitions. Resource
observations include the normalized URL identity, graph lifetime, incident
parent/relation edges, current state and kind, sticky prefetch state,
transformation summaries and fetch-attempt identity. Their occurredAt value is
captured at the registry transition, before publication or consumer handling.
The registry publishes directly through `YameEvents`; tests install an isolated
real broker and record through a subscriber. Application composition registers
consumers early, supervises fatal overload and coordinates shutdown.
The TUI consumes these observations incrementally through its existing event
subscriber, without hooks or registry reads. Its independent projection retains
graph lifetime, resource and fetch identity, associations and domain usage values.
See the [projection behavior and limits](yame-events.md#proxy-dashboard-projection)
and [event contract](yame-events.md#event-contract).

Reconnect never resets or replaces the process registry. If an explicit reset is
needed, its contract is to clear retained data in place, preserve registry
identity, and invalidate outstanding fetch attempts so obsolete work cannot
restore cleared state. Implementing that reset remains tracked by
[#104](https://github.com/skasti/yame/issues/104).

## Upstream acquisition and legacy delivery are separate phases

YAME fully acquires an eligible finite upstream response before compatibility transformation and client delivery. This separates modern upstream HTTP/TLS behavior from the slow HTTP/1.0 response sent across serial PPP.

The client-visible response must have finite framing appropriate for Netscape-class clients: no chunked transfer encoding, a correct `Content-Length`, and `Connection: close` where required by the compatibility boundary.

## Partial responses are not full representations

`206 Partial Content` bodies are byte ranges, not complete source representations. Ordinary full-body transforms and transformed-representation caching must bypass them unless an explicitly range-aware transform is implemented.

## Cache identity includes the transformation profile

A transformed representation is reusable only for an equivalent upstream source and transformation profile. The profile captures transformation semantics/configuration that affect client-visible bytes.

Source validators may survive deterministic transformation; transformed bytes and byte-specific metadata must not be confused with source identity.

## Cache and in-flight work invariants

Resource caching and in-flight coalescing have different identity requirements and should remain separate concepts.

- Cache identity answers which client-ready representation may be reused for a resource/profile.
- In-flight identity answers whether two concurrent operations are processing the same effective source/request state.
- Fingerprints must include all semantically relevant status/header/body or request state and must normalize names with locale-independent rules.
- Header ordering or equivalent input ordering must not create accidental fingerprint differences.
- Cached/shared values are immutable snapshots. Mutable byte arrays, maps, and header lists must be defensively copied at API boundaries.
- A producer must publish the cacheable result before completing shared in-flight work. Otherwise a new request can fall into the gap between in-flight completion and cache insertion and duplicate the work.
- Waiters must not redundantly republish the same cache entry.

## Pipeline-state invariant

Transformer applicability and cacheability are evaluated against the representation as it evolves through the pipeline. Do not make a separate preflight decision against only the original representation when later transforms may change headers, bytes, or transformer applicability.

Bodyless responses may still participate in resource-level transforms when header/status-based transforms are valid. Conversely, partial-body responses such as `206 Partial Content` must bypass ordinary full-representation transformation/cache handling unless explicit range-aware semantics are implemented.

## HTML cleanup and element rules

The structural stages run in this order: optional `readability`, then `script-remover`, `style-remover`,
`attribute-cleaner`, then `element-simplifier`. Attribute cleanup removes
upstream inline styles before element rules add explicitly configured styles.
URL rewriting and image optimization run afterward.

`element-simplifier.ini` is loaded alongside `yame.ini` into immutable rules
when the HTTP configuration first needs them, then passed through it into the
pipeline. Neither request handling nor transformation reads the file. Restarting
YAME applies edits and creates fresh representation caches, preserving the
stable-pipeline assumption for source validators and cached transformed output.
ElementSimplifierSettings owns the typed default mappings. The shared configuration
repository reads and writes the INI file through that feature definition. See the README
for the format and editing behavior.

Live on/off settings are separate from the immutable INI rules. The HTTP handler
uses an injected store-backed provider to construct one immutable
`HtmlTransformerSettings` object for each request before fetching upstream. Its transformation
profile and transformed-cache/in-flight-work keys include all effective switch
values. Element simplification requires both the rule file's general `enabled`
setting and the `/transformers` switch. The same source bytes under different settings never share transformed
output. Source acquisition may still be coalesced because it is independent of
the transformation profile. Already-running requests retain their settings object.

Mappings affect only explicitly configured tags, including matching closing
tags. Generated style values are escaped as attributes. Expansion is limited
by `maxResponseBytes`; an oversized result leaves the representation from the
preceding stage intact. These transforms preserve the upstream source and
operate only on complete identity-encoded `200 text/html` representations.

## Image dimensions

The HTML compatibility stage applies the same proportional sizing policy as
JPEG/PNG optimization to literal `<img>` tags that contain numeric pixel
`width` and `height` attributes. The default maximum is `600x400`, so the
result stays within a `640x480` legacy display while preserving aspect ratio.
Tags with missing dimensions or non-pixel values are left unchanged. The
transformer does not inspect or fetch the referenced image; image-body
optimization is an independent later step.

## Untrusted binary input

Image and other binary transformers process untrusted Internet data. They must therefore make expensive work deliberate and bounded:

- enforce encoded-size and decoded-work limits before full decode where possible;
- inspect dimensions/metadata cheaply before materializing large decoded buffers;
- disable unnecessary metadata parsing and backward seeking when the decoder API supports it;
- avoid implicit filesystem/temp-file caches when an explicit bounded in-memory stream is available;
- keep failure behavior safe: malformed/unsupported data should normally remain untransformed rather than destabilizing the proxy;
- optimization transforms should not replace the source when the candidate representation is larger unless compatibility requires transcoding regardless of size.

Tests should cover the boundary/negative paths explicitly, not only the happy path.

## PNG output and transparency

`PngResourceTransformer` handles `image/png`, independently of
`JpegResourceTransformer`, which handles JPEG. Both are registered as separate
optimization stages in the resource pipeline and share `LegacyImageCodec` for
in-memory ImageIO decoding and resizing. They use the same `600x400` canvas,
no upscaling, a 16-million decoded-pixel limit, and a 48 MiB estimated decoded-raster limit.
Before full decode, the image reader's default output sample layout (element size and elements
per pixel) is used to estimate raster memory; images exceeding either limit pass through.
This bounds the expected main raster allocation, not every temporary decoder buffer or
aggregate memory use across simultaneous requests. An encoded-input limit is checked before
parsing/decoding: the proxy supplies its existing `maxResponseBytes` budget
(default 16 MiB); standalone image policies default to 32 MiB. Output uses the
existing source/transformed representation cache and preserves source validators.
JPEG optimization runs before PNG optimization so PNG-to-JPEG candidates are
not recompressed by the JPEG stage.

Changing format updates `Content-Type` and removes source byte lengths/digests;
the HTTP boundary calculates the final `Content-Length`.

Netscape Navigator 4.08 can display PNG, but ignores PNG transparency
([PNG: The Definitive Guide, browser support table](https://www.libpng.org/pub/png/book/chapter02.html)).
The deterministic policy is:

- Images fitting an exact 256-entry palette become a non-interlaced GIF. No
  color quantization is applied. Binary alpha uses one palette entry, allowing
  up to 255 opaque colors. RGB values of fully transparent pixels are ignored;
  an opaque black pixel stays distinct from a transparent black pixel.
- Palette artwork and binary-transparent images use nearest-neighbor reduction,
  preserving colors and binary alpha. Opaque high-color images use bilinear
  reduction. All resizing preserves aspect ratio within the shared canvas.
- Opaque high-color PNGs may become non-progressive baseline JPEG at the shared
  JPEG quality (default 0.55). A round-trip comparison against the resized RGB
  image requires channel RMS error at most 12 on the 0–255 scale and at most
  1% of pixels with any channel error above 48. This is a conservative numeric
  guard against compression damage, not a guarantee of perceptual equivalence.
- Partial alpha and binary-transparent images exceeding GIF palette capacity
  pass through unchanged. There is no alpha threshold, lossy palette reduction
  or guessed page-background matte. APNG also passes through; the stock PNG
  decoder would otherwise silently discard its animation.
- Malformed data, a mismatch between declared format and decoder format,
  encoded bodies and images exceeding the resource limits remain unchanged.
- Every candidate must be strictly smaller than the current representation.
  The original headers and bytes remain intact on all fallback paths.

Passthrough is deliberate: partial-alpha images and other unsupported cases
retain Netscape's original PNG transparency limitation. Full-alpha rendering on
an arbitrary page background is outside this policy. Even an exact transparent
GIF is declined if it would increase transfer size. Tests generate deterministic
fixtures and verify format, pixels/alpha, size, limits, HTTP framing and cached
identical-source reuse without relying on external image downloads.

## Visual image transformation examples

The deterministic image transformer tests also generate an offline, side-by-side visual
gallery from synthetic PNG/JPEG fixtures using the **production** resource transformation
pipeline. It demonstrates a binary-transparent logo converted to GIF, exact-palette
artwork, PNG-to-JPEG, JPEG recompression, and a partially transparent PNG deliberately
left unchanged. Original and resulting files are shown against checkerboard and dark
backgrounds, alongside their dimensions, encoded sizes, and percentage saved.

Run `./gradlew test --tests '*ImageTransformationVisualReportTest'` to generate
`build/reports/image-transformations/index.html` with its referenced image files.
The pull-request CI uploads this directory as the
`yame-image-transformations` artifact, linked from the build job summary.
Download and extract the full archive, then open `index.html` locally.

These fixtures are repeatable behavioral examples, **not** a representative corpus
of real website logos/photos. Visual checks in Netscape 4.08 are still useful,
especially for browser-specific GIF transparency rendering.

## Page interpretation

[ADR 0014](adrs/0014-page-interpretation.md) records the interpretation/renderer boundary.
The optional `readability` structural transformer uses
[Readability4J 1.0.8](https://github.com/dankito/Readability4J) through a small
`PageInterpreter` interface. It receives original HTML and the final upstream URI,
before script/style/attribute cleanup removes information useful to the library.
An `InterpretedPage` carries title, byline, extracted HTML and effective base URI;
it does not expose library types. Additional libraries can implement this interface
without changing the renderer or introducing a runtime plugin system.

`LegacyHtmlRenderer` owns the client representation. It accepts only a small
HTML vocabulary for headings, paragraphs, lists, code, tables, images and links,
escapes metadata, drops scripts/styles/forms and event handlers, and permits only
HTTP(S) resource URLs and HTTP(S)/mailto links. Relative references use the source
base URI (including a valid HTTP(S) `<base>`); the existing compatibility stage
then rewrites HTTPS links and registers routes. Non-ASCII characters are emitted
as named or decimal numeric entities so they survive re-encoding with the source HTTP charset. Hexadecimal numeric references emitted by jsoup are converted after HTML escaping; literal entity examples in text remain escaped. Image tag
and image body optimization remain independent later stages.

The switch is off by default because article extraction can intentionally discard
menus, forms, repository file lists and other useful non-article content. The TUI
registers `/transformers/readability/on|off` through the existing transformer
palette; request-scoped settings and profile keys prevent stale transformed-cache
reuse after toggling it. No new subscription or configuration reader is needed.

Only complete, identity-encoded `200 text/html` GET navigations are eligible.
Inputs are capped at 1 MiB encoded and decoded characters, 10,000 markup openings,
30,000 DOM nodes and depth 128. DOM limits are checked before Readability4J runs;
its element limit is also set explicitly. These budgets bound input/traversal
work, rather than promising a hard wall-clock timeout. No library network calls
or script execution occur. Empty extraction, fewer than 200 text characters,
ordinary parser failures, excessive input work or output beyond `maxResponseBytes`
retain the prior representation for ordinary cleanup. Source bytes remain untouched.

Readability4J is isolated behind the adapter and uses an explicitly selected
current jsoup dependency rather than its old transitive parser version.
Deterministic synthetic fixtures cover news, documentation, a GitHub-shaped README,
and navigation-only fallback. They test the real library and production pipeline,
relative/base URLs, Unicode, unsafe markup, code/lists/tables, limits, HTTP framing
and live same-URL toggles. They are not captured real-world websites or proof of
Netscape rendering fidelity. General menu/layout recognition and a dedicated
GitHub interpreter are not implemented by this first adapter.

### HTML character decoding

The shared text-body rewrite helper resolves `text/html` character encoding before
any cleanup or Readability interpretation: byte-order mark first, then a valid
HTTP charset, then a valid `meta charset` or `meta http-equiv=Content-Type`
declaration in the first 1024 bytes. A bounded jsoup parse of that prefix avoids
mistaking comments, script contents or quoted attributes for metadata. Invalid
labels are ignored. HTML's legacy Latin-1/ASCII labels and undeclared fallback use
Windows-1252 so smart punctuation does not become C1 control characters. A UTF-16
meta declaration in an ASCII-compatible head is treated as UTF-8; real UTF-16
input is recognized through its BOM. This is deliberately a small HTML policy,
not a complete encoding-sniffing implementation. Non-HTML text retains its prior
HTTP/BOM/ISO-8859-1 behavior. Charset detection alone does not rewrite bytes;
unchanged transformations and the original resource representation remain intact.

The reader renderer serializes numerically escaped characters in decimal form
(for example `&#8211;` for an en dash), including metadata and attributes. This
prevents jsoup's hexadecimal reference syntax from leaking into the legacy view.
Norwegian letters, punctuation, soft hyphens and word joiners are covered by
regression tests alongside literal entity examples.
