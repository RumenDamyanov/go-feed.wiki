# ⚡ Quick Start

```go
f := feed.New()
f.SetTitle("My Blog Feed").
    SetDescription("Latest posts from my blog").
    SetLink("https://example.com").
    SetLanguage("en-us")

f.AddItem(feed.Item{
    Title:       "First Post",
    Description: "This is my first blog post",
    Link:        "https://example.com/posts/first-post",
    Author:      "Rumen Damyanov",
    PubDate:     time.Now(),
})

rss, err := f.RSS()
if err != nil {
    log.Fatal(err)
}
_ = rss

f.SetFeedURL("https://example.com/feed.json")
body, err := f.JSONFeed()
```

`RSS`, `Atom`, and `JSONFeed` return `[]byte` and an error. There is no `Render` method. `JSONFeed` writes JSON Feed 1.1. `SetFeedURL` sets `feed_url`.

`Add` is the short form: title, description, link, author, and publication time.
