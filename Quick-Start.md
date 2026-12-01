# ⚡ Quick Start

```go
f := feed.New()
f.SetTitle("My Blog Feed").
    SetDescription("Latest posts from my blog").
    SetLink("https://example.com").
    SetFeedURL("https://example.com/feed.json").
    SetLanguage("en-US")

f.AddItem(feed.Item{
    Title:       "First Post",
    Description: "<p>This is my first blog post</p>",
    ContentText: "This is my first blog post",
    Link:        "https://example.com/posts/first-post",
    GUID:        "https://example.com/posts/first-post",
    Author:      "Rumen Damyanov",
    PubDate:     time.Now(),
})

rss, err := f.RSS()
if err != nil {
    log.Fatal(err)
}

atom, err := f.Atom()
if err != nil {
    log.Fatal(err)
}

body, err := f.JSONFeed()
if err != nil {
    log.Fatal(err)
}
```

`RSS`, `Atom`, and `JSONFeed` each return `[]byte` and an error. There is no `Render` method.

`JSONFeed` writes [JSON Feed 1.1](https://www.jsonfeed.org/version/1.1/). Serve those bytes as `application/feed+json`. `SetFeedURL` sets `feed_url`. The feed link becomes `home_page_url`.

`Add` is the short form: title, description, link, author, and publication time.

See [Formats](Formats) for the field mapping.
