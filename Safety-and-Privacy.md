# Safety and Privacy

Draw Studio contains multiple canvas-safety layers designed to stop mouse drawing from leaving the selected target area.

Safety components include canvas bounds, safe polygons, brush insets, fill masks, segment clipping and final mouse guards.

## Privacy

Draw Studio is designed to work locally:

- no telemetry
- no automatic crash-report upload
- no remote bug-report backend
- no automatic diagnostics upload
- local runtime safety reports

Loading an image from a URL is one of the normal features that can make an HTTP/HTTPS request when explicitly used.
