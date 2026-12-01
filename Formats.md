# 📄 Formats

| Call | Result |
| --- | --- |
| `f.RSS()` | RSS 2.0 |
| `f.Atom()` | Atom 1.0 |
| `f.JSONFeed()` | [JSON Feed 1.1](https://www.jsonfeed.org/version/1.1/) |

`JSONFeed()` writes `version` as `https://jsonfeed.org/version/1.1`. Serve the bytes as `application/feed+json`. `SetFeedURL` sets `feed_url`. The feed link is `home_page_url`. An item `id` is `GUID`, or `Link` when `GUID` is empty. HTML in `Description` becomes `content_html`. Plain text becomes `content_text`.

`Validate()` requires a title, a description, and a link. `RSS()`, `Atom()`, and `JSONFeed()` call that check and return the same error.

Dates in RSS use RFC 822. Dates in Atom and JSON Feed use RFC 3339.
