# 🧩 Frameworks

Each adapter takes a function that returns the feed. Gin, Echo, Fiber, and Chi export the same three handlers.

```go
import ginadapter "go.rumenx.com/feed/adapters/gin"

r.GET("/feed.xml", ginadapter.Feed(func() *feed.Feed {
    return createFeed()
}))

r.GET("/atom.xml", ginadapter.AtomFeed(func() *feed.Feed {
    return createFeed()
}))

r.GET("/feed.json", ginadapter.JSONFeed(func() *feed.Feed {
    f := createFeed()
    f.SetFeedURL("https://example.com/feed.json")
    return f
}))

r.GET("/feed", ginadapter.FeedWithFormat(func() *feed.Feed {
    return createFeed()
}))
```

`Feed` serves RSS. `AtomFeed` serves Atom. `JSONFeed` serves JSON Feed 1.1 as `application/feed+json`. `FeedWithFormat` reads `?format=` and accepts `rss`, `atom`, `json`, and `jsonfeed`.

Runnable servers are in `examples/frameworks/` and `examples/basic`. The basic server listens on `:8081` and serves `/feed.json`.
