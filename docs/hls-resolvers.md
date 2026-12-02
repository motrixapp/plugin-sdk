# Native HLS resolver results

English | [简体中文](hls-resolvers.zh-CN.md)

This contract is proposed alongside [Motrix #2583](https://github.com/agalwood/Motrix/issues/2583).
It requires the corresponding host implementation. Releases through Motrix 2.5.1
ignores HLS resolver results; new SDK types alone do not add host support.
Before distribution, set `engines.motrix` to the first host release that ships
the implementation. Desktop and Server use the process-lifetime media
coordinator, including when the browser bridge or remote Extension access is
disabled. Explicit yt-dlp quality, manual extraction and per-task proxy choices
retain their existing extraction path; automatic HLS handoff accepts one URL.

## Register a resolver

Declare category `site-resolver`, required permission `http`, and a public
command named exactly `<pluginId>.resolve`. Its arguments are `{ url: string,
cookies?: string }`. The host tries eligible enabled plugins in builtin-first,
then plugin-id order. Return `null` for unsupported URLs.

```ts
import { commands, http, type HlsResolverResult } from 'motrix:plugin-api'

commands.register<{ url: string; cookies?: string }, HlsResolverResult | null>(
  'example.hls.resolve',
  async ({ url }) => {
    const response = await http.request({ url, responseType: 'json' })
    const wrapper = response.body as { playlist: string; baseUrl: string }
    return {
      kind: 'hls',
      playlist: wrapper.playlist,
      baseUrl: wrapper.baseUrl,
      container: 'mp4',
    }
  }
)
```

This example assumes a synthetic JSON wrapper. A real resolver validates and
decodes its source-specific wrapper before returning; it does not download
segments. Declare the public command in `contributes.commands`, with an
`argsSchema` accepting `url` and optional `cookies`. The manifest's
`hostPermissions` must cover the source page, playlist base URLs, every segment,
initialization segment and AES-128 key URL. Guest output cannot override them.

## Result fields

| Field | Meaning |
| --- | --- |
| `kind` | Exactly `"hls"`. |
| `playlist` | Decoded media playlist beginning with `#EXTM3U`, containing `#EXT-X-ENDLIST`; maximum 5 Mi characters. |
| `baseUrl` | Absolute HTTP(S) URL used to resolve relative references; never fetched by the host. |
| `audio` | Optional separate audio `{ playlist, baseUrl }` with the same rules. |
| `headers` | Explicit segment/init request headers. |
| `keyHeaders` | AES-128 key request headers; defaults to `headers`. |
| `expiresAt` | Optional positive integer Unix time in milliseconds; new requests, retries and Resume reject expired input. |
| `container` | `mp4` (default), `mkv`, or `ts`. |
| `title` | Output filename hint; sanitized and collision-checked by the host. |

Both playlists must be complete VOD media playlists. Resolve master playlists
and choose renditions in the plugin first. Live HLS and unsupported encryption
are rejected. Standard HLS byte ranges and AES-128 keys use the native parser
and downloader. Invalid or unauthorized HLS results fail before task creation.

Header names/values are validated, with at most 64 headers per map. The host
removes connection/proxy headers, `Host`, `Content-Length` and `Range`;
playlist byte ranges supply Range. Explicit Cookie and Authorization headers
are allowed within the plugin's host policy. Use narrow host permissions.
Browser cookies supplied to the resolver are not automatically replayed to
media or key URLs.

Plugin-resolved segment and key redirects are rejected: supply final URLs so
engine redirects cannot bypass per-hop permission checks. Segment downloads
require an engine reporting `HttpRedirectPolicyV1`; older system engines fail
before submission. Expiry is checked
before requests; an accepted request may finish after expiry. Credentials are
not refreshed automatically. Authorization failures become native task errors
after bounded retry. Resolve and submit the source again for fresh input.

## Lifecycle and recovery

Motrix creates one native HLS parent task. Its coordinator owns downloading,
progress, speed, queueing, bounded retry, decryption and FFmpeg finalization.
Pause freezes scheduling and pauses active engine transfers; Resume continues
within the same running host.

Decoded playlists and per-file progress are persisted in host-owned media
metadata. Headers, keys and permission contexts are not a durable replay recipe.
As with existing native media tasks, an unfinished task becomes Error after
host restart; it does not automatically resume or replay credentials. Resolve
and submit the page again. Completed output remains usable. This contract
does not modify `beforeCreate.update()` or grant plugins access to the
extension-only `download/submit` method.
