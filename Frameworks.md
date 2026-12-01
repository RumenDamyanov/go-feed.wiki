# 🧩 Frameworks

Each adapter takes a function that returns the feed.

```go
import ginadapter "go.rumenx.com/feed/adapters/gin"

r.GET("/feed.xml", ginadapter.Feed(func() *feed.Feed {
    return createFeed()
}))
```

`AtomFeed` serves Atom. `JSONFeed` serves JSON Feed 1.1 as `application/feed+json`. `FeedWithFormat` chooses RSS, Atom, or JSON from `?format=`. The same functions exist for Echo, Fiber, and Chi.

Runnable servers are in `examples/frameworks/`.
