# 📝 Items

`AddItem` appends one item. `AddItems` appends a slice. A second call does not replace the first item.

```go
f.AddItem(feed.Item{
    Title:      "First Post",
    Description: "This is my first blog post",
    Link:       "https://example.com/posts/first-post",
    Author:     "Rumen Damyanov",
    PubDate:    time.Now(),
    Categories: []string{"blog"},
})
```

`SetImage` sets the feed-level image. Item enclosures are fields on `feed.Item`.
