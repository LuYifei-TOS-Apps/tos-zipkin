# Zipkin for TOS 7

This package runs OpenZipkin 3.6.1 Slim. Open the web UI from App Center or browse to `http://NAS:19292/zipkin/`. Set your application's Zipkin exporter to send spans to `http://NAS:19292/api/v2/spans`. Send a request to that application and look for its service name in the Zipkin UI.

The service runs as UID/GID `1000:1000`. It uses Zipkin's in-memory store with a limit of 50,000 spans. Older traces are evicted when the limit is reached, and the store starts empty after restart. Access to the HTTP UI and ingestion endpoints is limited by your network. Keep both endpoints on a trusted network and avoid including credentials or private payloads in spans.

[Privacy policy](PRIVACY.md) · [OpenZipkin quick start](https://zipkin.io/pages/quickstart) · [Apache License 2.0](https://github.com/openzipkin/zipkin/blob/3.6.1/LICENSE)
