# Interactive HTML graph export

The scope PRD (`tethys-l6nt`) excludes shipping a browser-based graph explorer with tethys.

## Why this is out of scope

An offline viewer needs its own rendering, navigation, filtering and asset packaging. Maintaining those features is separate from making the underlying analyses reliable. No current analysis requires a browser, and consumers can build visualizations from structured results without making the CLI responsible for a second interface.

Reconsider if a specific analysis requires interactive exploration and the maintainer explicitly accepts ownership of the viewer and its offline distribution.

## Prior requests

- `tethys-lwzo`: Interactive HTML graph export
