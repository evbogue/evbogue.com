# Historical timeline data

The interactive timeline was retired in favor of ANProto App at
[evbogue.com/app](https://evbogue.com/app). Its page links redirect to the app
and keep valid signed post IDs in the fragment. The timeline UI and its
Wiredove snapshots are available in Git history.

The legacy site still serves historical media and blocks at their original
URLs, and supports read-only archive export. Keep the existing untracked
`timeline-data/` directory and its backups. Run `deno task timeline:test`
to check signed records and media against disposable stores.
