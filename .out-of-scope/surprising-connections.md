# Surprising connections

The scope PRD (`tethys-l6nt`) excludes ranking cross-file connections by directory distance and reference-kind weights.

## Why this is out of scope

Moving a file can change its score without changing any dependency. A call across distant directories can be routine, while a call between neighboring files can cross an important boundary. No review or CI workflow has been identified where this ranking would guide a decision better than the existing callers, impact or coupling results.

Reconsider when a concrete workflow identifies the decision, gives examples of useful and misleading results, and explains how to evaluate the ranking.

## Prior requests

- `tethys-h3mv`: Surprising connections: cross-file edges scored by file-path distance
