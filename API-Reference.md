# API Reference

Complete reference for go-feed API methods and types.

## Core Types

### Feed Type

The main feed structure that holds all feed metadata and items.

```go
type Feed struct {
    // Private fields - use setter/getter methods
}
```

### Item Type

Represents a single feed item (article, post, etc.).

```go
type Item struct {
    Title       string      // Item title (required)
    Description string      // Item description/summary
    Link        string      // Item URL
    Author      string      // Author email or "email (name)" format
    PubDate     time.Time   // Publication date
    GUID        string      // Unique identifier
    Categories  []string    // Item categories/tags
    Enclosure   *Enclosure  // Media attachment (optional)
    Images      []Image     // Associated images (optional)
}
```

### Supporting Types

```go
type Enclosure struct {
    URL    string // Media file URL
    Length string // File size in bytes
    Type   string // MIME type (e.g., "audio/mpeg")
}

type Image struct {
    URL   string // Image URL
    Title string // Image title/alt text
    Link  string // Link when image is clicked
}
```

## Feed Methods

### Constructor

#### New()
Creates a new empty feed.

```go
func New() *Feed
```

**Example:**
```go
f := feed.New()
```

### Feed Metadata Setters

#### SetTitle(title string)
Sets the feed title (required).

```go
func (f *Feed) SetTitle(title string)
```

#### SetDescription(description string)
Sets the feed description (required).

```go
func (f *Feed) SetDescription(description string)
```

#### SetLink(link string)
Sets the main feed URL (required).

```go
func (f *Feed) SetLink(link string)
```

#### SetLanguage(language string)
Sets the feed language (e.g., "en-us").

```go
func (f *Feed) SetLanguage(language string)
```

#### SetCopyright(copyright string)
Sets the feed copyright notice.

```go
func (f *Feed) SetCopyright(copyright string)
```

#### SetManagingEditor(email string)
Sets the managing editor email and name.

```go
func (f *Feed) SetManagingEditor(email string)
```

**Format:** `"email@example.com (Name)"` or just `"email@example.com"`

#### SetWebmaster(email string)
Sets the webmaster email and name.

```go
func (f *Feed) SetWebmaster(email string)
```

#### SetTTL(minutes int)
Sets cache TTL in minutes.

```go
func (f *Feed) SetTTL(minutes int)
```

#### SetImage(image Image)
Sets the main feed image.

```go
func (f *Feed) SetImage(image Image)
```

### Feed Metadata Getters

#### GetTitle() string
Returns the feed title.

```go
func (f *Feed) GetTitle() string
```

#### GetDescription() string
Returns the feed description.

```go
func (f *Feed) GetDescription() string
```

#### GetLink() string
Returns the feed link.

```go
func (f *Feed) GetLink() string
```

#### GetLanguage() string
Returns the feed language.

```go
func (f *Feed) GetLanguage() string
```

#### GetCopyright() string
Returns the feed copyright.

```go
func (f *Feed) GetCopyright() string
```

#### GetManagingEditor() string
Returns the managing editor.

```go
func (f *Feed) GetManagingEditor() string
```

#### GetWebmaster() string
Returns the webmaster.

```go
func (f *Feed) GetWebmaster() string
```

#### GetTTL() int
Returns the TTL in minutes.

```go
func (f *Feed) GetTTL() int
```

#### GetImage() *Image
Returns the feed image.

```go
func (f *Feed) GetImage() *Image
```

#### GetItems() []Item
Returns all feed items.

```go
func (f *Feed) GetItems() []Item
```

### Item Management

#### AddItem(item Item)
Adds a single item to the feed.

```go
func (f *Feed) AddItem(item Item)
```

**Example:**
```go
f.AddItem(feed.Item{
    Title:       "Blog Post",
    Description: "Post description",
    Link:        "https://example.com/post",
    PubDate:     time.Now(),
})
```

#### AddItems(items []Item)
Adds multiple items to the feed.

```go
func (f *Feed) AddItems(items []Item)
```

#### Add(title, description, link, author string, pubDate time.Time)
Convenience method for adding simple items.

```go
func (f *Feed) Add(title, description, link, author string, pubDate time.Time)
```

**Example:**
```go
f.Add(
    "Post Title",
    "Post description", 
    "https://example.com/post",
    "author@example.com",
    time.Now(),
)
```

### Feed Generation

#### RSS() ([]byte, error)
Generates RSS 2.0 XML.

```go
func (f *Feed) RSS() ([]byte, error)
```

**Returns:** XML bytes and potential validation error.

**Example:**
```go
rss, err := f.RSS()
if err != nil {
    log.Fatal(err)
}
fmt.Println(string(rss))
```

#### Atom() ([]byte, error)
Generates Atom 1.0 XML.

```go
func (f *Feed) Atom() ([]byte, error)
```

**Returns:** XML bytes and potential validation error.

**Example:**
```go
atom, err := f.Atom()
if err != nil {
    log.Fatal(err)
}
fmt.Println(string(atom))
```

## Validation

Both `RSS()` and `Atom()` methods validate the feed before generation:

### Required Fields
- **Title** - Feed must have a title
- **Description** - Feed must have a description  
- **Link** - Feed must have a main link

### Validation Errors

```go
var (
    ErrMissingTitle       = errors.New("feed title is required")
    ErrMissingDescription = errors.New("feed description is required")
    ErrMissingLink        = errors.New("feed link is required")
)
```

## Framework Adapters

### Common Adapter Pattern

All framework adapters follow the same pattern:

```go
type FeedGenerator func() *feed.Feed

func Feed(generator FeedGenerator) FrameworkHandler
func AtomFeed(generator FeedGenerator) FrameworkHandler  
func FeedWithFormat(generator FeedGenerator) FrameworkHandler
```

### Gin Adapter

```go
import "github.com/rumendamyanov/go-feed/adapters/gin"

// Methods
ginadapter.Feed(generator FeedGenerator) gin.HandlerFunc
ginadapter.AtomFeed(generator FeedGenerator) gin.HandlerFunc
ginadapter.FeedWithFormat(generator FeedGenerator) gin.HandlerFunc
```

### Echo Adapter

```go
import "github.com/rumendamyanov/go-feed/adapters/echo"

// Methods
echoadapter.Feed(generator FeedGenerator) echo.HandlerFunc
echoadapter.AtomFeed(generator FeedGenerator) echo.HandlerFunc
echoadapter.FeedWithFormat(generator FeedGenerator) echo.HandlerFunc
```

### Fiber Adapter

```go
import "github.com/rumendamyanov/go-feed/adapters/fiber"

// Methods
fiberadapter.Feed(generator FeedGenerator) fiber.Handler
fiberadapter.AtomFeed(generator FeedGenerator) fiber.Handler
fiberadapter.FeedWithFormat(generator FeedGenerator) fiber.Handler
```

### Chi Adapter

```go
import "github.com/rumendamyanov/go-feed/adapters/chi"

// Methods
chiadapter.Feed(generator FeedGenerator) http.HandlerFunc
chiadapter.AtomFeed(generator FeedGenerator) http.HandlerFunc
chiadapter.FeedWithFormat(generator FeedGenerator) http.HandlerFunc
chiadapter.FeedMiddleware(generator FeedGenerator) func(http.Handler) http.Handler
```

## Usage Examples

### Complete Feed Setup

```go
package main

import (
    "time"
    "github.com/rumendamyanov/go-feed"
)

func main() {
    // Create feed
    f := feed.New()
    
    // Set metadata  
    f.SetTitle("My Blog")
    f.SetDescription("Latest blog posts")
    f.SetLink("https://myblog.com")
    f.SetLanguage("en-us")
    f.SetCopyright("© 2025 My Blog")
    f.SetManagingEditor("editor@myblog.com (Blog Editor)")
    f.SetTTL(60)
    
    // Set feed image
    f.SetImage(feed.Image{
        URL:   "https://myblog.com/logo.png",
        Title: "My Blog Logo",
        Link:  "https://myblog.com",
    })
    
    // Add items with rich content
    f.AddItem(feed.Item{
        Title:       "Advanced Go Patterns",
        Description: "Exploring advanced patterns in Go programming",
        Link:        "https://myblog.com/advanced-go",
        Author:      "author@myblog.com (John Doe)",
        PubDate:     time.Now(),
        GUID:        "https://myblog.com/advanced-go",
        Categories:  []string{"go", "programming", "advanced"},
        Enclosure: &feed.Enclosure{
            URL:    "https://myblog.com/podcast/episode-1.mp3",
            Length: "15360000",
            Type:   "audio/mpeg",
        },
        Images: []feed.Image{
            {
                URL:   "https://myblog.com/images/go-patterns.jpg",
                Title: "Go Patterns Diagram",
                Link:  "https://myblog.com/advanced-go",
            },
        },
    })
    
    // Generate feeds
    rss, err := f.RSS()
    if err != nil {
        panic(err)
    }
    
    atom, err := f.Atom()
    if err != nil {
        panic(err)
    }
    
    // Use the generated feeds...
}
```

### Framework Integration Example

```go
// Gin example with error handling
r.GET("/feed.xml", func(c *gin.Context) {
    f := feed.New()
    f.SetTitle("My API Feed")
    
    // Add items...
    
    rss, err := f.RSS()
    if err != nil {
        c.JSON(500, gin.H{"error": err.Error()})
        return
    }
    
    c.Header("Content-Type", "application/xml; charset=utf-8")
    c.Header("Cache-Control", "public, max-age=3600")
    c.Data(200, "application/xml; charset=utf-8", rss)
})
```

## Error Handling

### Validation Errors

```go
rss, err := f.RSS()
if err != nil {
    switch err {
    case feed.ErrMissingTitle:
        // Handle missing title
    case feed.ErrMissingDescription:
        // Handle missing description  
    case feed.ErrMissingLink:
        // Handle missing link
    default:
        // Handle other errors
    }
}
```

### Best Practices

1. **Always check errors** from `RSS()` and `Atom()` methods
2. **Validate required fields** before generation
3. **Use appropriate HTTP headers** when serving feeds
4. **Implement caching** for better performance
5. **Handle encoding properly** (UTF-8)

## Next Steps

- 📚 [Basic Usage](Basic-Usage) - Learn core concepts
- 🚀 [Advanced Usage](Advanced-Usage) - Rich content features  
- 🔌 [Framework Integration](Framework-Integration) - Web framework setup
- 🎯 [Best Practices](Best-Practices) - Production optimization
