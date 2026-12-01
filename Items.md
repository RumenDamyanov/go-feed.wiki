# 📝 Items

`AddItem` appends one item. `AddItems` appends a slice. A second call does not replace the first item.

```go
f.AddItem(feed.Item{
    Title:       "First Post",
    Description: "<p>This is my first blog post</p>",
    ContentText: "This is my first blog post",
    Link:        "https://example.com/posts/first-post",
    GUID:        "https://example.com/posts/first-post",
    Author:      "Rumen Damyanov",
    PubDate:     time.Now(),
    Categories:  []string{"blog"},
    Images: []feed.Image{{
        URL: "https://example.com/images/post.jpg",
    }},
    Enclosure: &feed.Enclosure{
        URL:    "https://example.com/audio/post.mp3",
        Length: "1048576",
        Type:   "audio/mpeg",
    },
})
```

`SetImage` sets the feed-level image. Item enclosures are fields on `feed.Item`.

JSON Feed uses the same item:

| Item field | JSON Feed member |
| --- | --- |
| `GUID`, or `Link` when `GUID` is empty | `id` |
| `Link` | `url` |
| `ExternalURL`, or `Source.URL` | `external_url` |
| HTML in `Description` | `content_html` |
| Plain `Description`, or `ContentText` | `content_text` |
| `Summary`, or the iTunes summary | `summary` |
| First `Images` entry | `image` |
| `BannerImage` | `banner_image` |
| `PubDate` | `date_published` |
| `DateModified`, or the Dublin Core date | `date_modified` |
| `Author` | `authors` |
| `Categories` | `tags` |
| `Language`, or the Dublin Core language | `language` |
| `Enclosure` and `Enclosures` | `attachments` |

An attachment needs a URL and a MIME type. The length becomes `size_in_bytes` when it is a positive integer. `DurationSeconds` on the enclosure, or an iTunes duration on the first attachment, becomes `duration_in_seconds`.
