# MegaClient-Cache

Forgotten client cache, distributed as Release assets.

The client (`CacheDownloader`) downloads `Forgotten.zip` from the release tag matching
its `CACHE_VERSION`. To update the cache: zip the cache folder, create a new release
(`v<N>`), upload `Forgotten.zip`, and bump `CACHE_VERSION` + the tag in `CacheDownloader`.
