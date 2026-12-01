# 📄 Formats

| Call | Result |
| --- | --- |
| `f.RSS()` | RSS 2.0 |
| `f.Atom()` | Atom 1.0 |

`Validate()` requires a title, a description, and a link. `RSS()` and `Atom()` call that check and return the same error.

Dates in RSS use RFC 822. Dates in Atom use RFC 3339.
