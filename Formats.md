# 📄 Formats

| Call | Result | Content type |
| --- | --- | --- |
| `f.RSS()` | RSS 2.0 | `application/xml` or `application/rss+xml` |
| `f.Atom()` | Atom 1.0 | `application/atom+xml` |
| `f.JSONFeed()` | [JSON Feed 1.1](https://www.jsonfeed.org/version/1.1/) | `application/feed+json` |

`JSONFeed()` sets `version` to `https://jsonfeed.org/version/1.1`.

```go
f.SetTitle("My Blog Feed").
    SetDescription("Latest posts").
    SetLink("https://example.com").
    SetFeedURL("https://example.com/feed.json").
    SetLanguage("en-US").
    SetFavicon("https://example.com/favicon.png")

w.Header().Set("Content-Type", feed.JSONFeedMIMEType)
body, err := f.JSONFeed()
```

| Feed field | JSON Feed member |
| --- | --- |
| `SetLink` | `home_page_url` |
| `SetFeedURL` | `feed_url` |
| `SetDescription` | `description` |
| `SetLanguage` | `language` |
| `SetImage` | `icon`, from the image URL |
| `SetFavicon` | `favicon` |
| `SetManagingEditor` | `authors` |
| `SetExpired` | `expired` |
| `SetNextURL` | `next_url` |
| `SetHubs` | `hubs` |

`Validate()` requires a title, a description, and a link. `RSS()`, `Atom()`, and `JSONFeed()` call that check and return the same error. `JSONFeed()` also requires a unique item id and either HTML or plain-text content. `next_url` must not equal `feed_url`.

Dates in RSS use RFC 822. Dates in Atom and JSON Feed use RFC 3339.

See [Items](Items) for how an item becomes a JSON Feed item.
