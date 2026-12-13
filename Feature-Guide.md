# Feature guide

### Map data to OBS
Choose the documented request method and parser, then configure output mapping from the response. Start with a small known result and change the local fixture before using an external service. Request settings belong to the source; avoid excessive polling or unintended write requests.

### Share data with compatible local plugins
Opt into native data snapshots when another local consumer needs typed values from the same result. Consumers should check freshness and availability; an unavailable snapshot is not a zero. A snapshot does not prove an output mapping succeeded.

### Request refresh and display images
Enable **Allow local refresh action** only for an eligible GET or file source when a compatible native plugin needs it. The worker coalesces and rate-limits admission; accepted means queued, not completed. Image decoding and HTML rasterization use bounded worker-side caching. Failed replacement images preserve the last successful internal frame.

## Detailed references

- [README](https://github.com/myrqyry/obs-urlsource/blob/4e0754718de06b444b906a19be5788dd8ed71bb8/README.md)

---

Documented against [public source 4e07547](https://github.com/myrqyry/obs-urlsource/tree/4e0754718de06b444b906a19be5788dd8ed71bb8) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/obs-urlsource/blob/master/README.md).
