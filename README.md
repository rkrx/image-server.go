# Turn product photos into uniform thumbnails and bundle images

![Before and after: the coffee dripper appears small beside the kettle and cup in the original photos. Autocrop trims the white margins so each product fills its thumbnail. The bundle pairs the kettle with both accessories.](doc/examples/coffee-bundle.webp)

The three catalog photos above have different amounts of white space. With
`autocrop=12,3&width=360&height=360&mode=contain`, each product fits a square
thumbnail with its proportions intact. The [bundle layout](composition.js)
uses the same originals to show the kettle alongside the dripper and cup in
a single image.

`image-server.go` is a self-hosted image proxy written in Go. It fetches
originals from your CMS or image store and serves the sizes requested by URL.
It follows the [RESTful Image API Specification](https://github.com/riapi/riapi)
with extensions for [autocrop](doc/url-parameters.md) and
[image composition](doc/compositions.md).

## How image delivery works

```mermaid
flowchart LR
    Client[Browser / App]
    Proxy["HTTP cache / CDN<br/>(optional)"]
    Server["image-server<br/>resize · compose · encode"]
    Cache[("Local file cache<br/>originals + derivatives")]
    Origin[Origin backend<br/>S3, HTTP, CMS, internal service]

    Client -- "GET /image.jpg?w=600&..." --> Proxy
    Proxy -- "cache miss" --> Server
    Proxy -- "cache hit (bytes)" --> Client
    Server -- "read / write" --> Cache
    Server -- "fetch original (on miss)" --> Origin
    Origin -- "original bytes" --> Server
    Server -- "200 encoded image" --> Proxy
```

The `image-server` process receives signed image URLs, fetches the untouched
original from the configured origin, applies the requested transformation and
encodes the result. Both the fetched original and the final derivative are
stored on the local filesystem so repeated requests for the same transformation
are answered from disk without touching the origin.

### Crawler access

`GET /robots.txt` returns a static UTF-8 text response that allows all
crawlers to access all paths, including image URLs with transformation
parameters. `HEAD /robots.txt` returns the same headers with an empty body.
Both requests bypass the image backend. To apply a different policy for a
specific host, serve that host's `/robots.txt` from the reverse proxy.

### Caching layers

Image responses include the cached derivative's modification time in
`Last-Modified`. Clients can send it back in `If-Modified-Since` on a
`GET` or `HEAD` request. An unchanged derivative returns `304 Not Modified`
with an empty body and the same cache policy as a successful image response.

Image paths retain their URL encoding when sent to the origin. For example,
`/100%25.jpg` requests the file named `100%.jpg`. If the origin returns
`404 Not Found`, the image server forwards that status.

A missing image (`404`) has a `max-age` of at most 60 seconds, capped by
`cacheMaxAgeInSeconds`. When caching is disabled or no positive lifetime
is configured, missing images return `Cache-Control: no-store`. Other
image request errors, including origin failures, also return `no-store`.

- **In front of the image server:** any HTTP cache can be placed between
  clients and the server because responses are plain, cacheable HTTP with
  `Cache-Control` and `Vary` set appropriately. Typical choices are
  [Varnish](https://varnish-cache.org/), [nginx](https://nginx.org/) as a
  caching reverse proxy, [Apache Traffic Server](https://trafficserver.apache.org/),
  or managed CDNs such as Cloudflare, Fastly, AWS CloudFront, Akamai or Bunny.
  A reverse proxy is strongly recommended for public traffic so that most
  requests never reach the Go process.
- **Inside the image server:** derivatives (and fetched originals) are
  persisted to `imageCacheDir` on the local filesystem. The cache key covers
  the request path, profile, dimensions, output format and encoder settings,
  so changing any of them produces a new entry without invalidating the
  previous one. Point `imageCacheDir` at a local SSD, a shared network volume
  (NFS/CIFS) or a Docker volume — anything that behaves like a POSIX
  filesystem works.
- **Origin backends:** anything that serves the untouched original over HTTP(S)
  by path is a valid origin — object storage such as S3, MinIO or Backblaze
  B2, another nginx/CDN that fronts your assets, a CMS or an internal
  microservice. Origin query parameters are not supported; the request path is
  appended to `[server].originalBackend`.

## Documentation

- [Getting started](doc/getting-started.md) — build with Go 1.26.11 or later,
  configure and run the server locally or in Docker.
- [URL parameters](doc/url-parameters.md) — the full list of transformation
  parameters, with an example request.
- [Request signing](doc/signing.md) — how to generate the `hash` value and
  configure the signing algorithm.
- [Image compositions](doc/compositions.md) — the `put` / `putb` / `canvas`
  parameters for layered compositions on top of a background or blank canvas.
- [JavaScript layout profiles](doc/compositions.md#javascript-layout-profiles) generate
  compositions from short signed URLs. Scripts can build child image paths with
  [`imageUrl(path, params)`](doc/compositions.md#building-child-image-urls). The [side-by-side example](doc/examples/side-by-side.js)
  places two images from the same or different sources on one canvas. The
  [root bundle layout](composition.js) accepts an ordered list of up to five
  individual images. Expand nested bundles before signing the URL as described
  in the [bundle request format](doc/compositions.md#bundle-request-format).
- [Output formats and encoder defaults](doc/output-formats.md) — AVIF/WebP/JPEG
  negotiation and encoder tuning.
- [CORS](doc/cors.md) — enable browser cross-origin requests to the image
  server.
- [Limits and quotas](doc/limits.md) — origin fetch, image processing and
  HTTP request limits.

The server reads `config.toml` using TOML 1.1 syntax. See the sample
configuration in [`config.sample.toml`](config.sample.toml) and the ready-to-use
composition examples in [`doc/examples`](doc/examples).
