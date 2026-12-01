# 🧩 Frameworks

Each adapter takes a function that returns the feed.

```go
import ginadapter "go.rumenx.com/feed/adapters/gin"

r.GET("/feed.xml", ginadapter.Feed(func() *feed.Feed {
    return createFeed()
}))
```

`AtomFeed` serves Atom. `FeedWithFormat` chooses RSS or Atom from the request. The same three functions exist for Echo, Fiber, and Chi.

Runnable servers are in `examples/frameworks/`.
