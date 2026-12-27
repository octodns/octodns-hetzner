---
type: patch
---
Raise errors from listing a zone's records instead of treating the zone as empty, so `secondary` mode zones, whose records the API does not list, now fail too
