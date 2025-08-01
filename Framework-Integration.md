# Framework Integration

Learn how to integrate go-feed with popular Go web frameworks.

## Available Adapters

go-feed provides ready-to-use adapters for popular Go web frameworks:

- **Gin** - Lightweight HTTP web framework
- **Fiber** - Express-inspired web framework  
- **Echo** - High performance, minimalist web framework
- **Chi** - Lightweight, idiomatic router
- **Standard net/http** - Built-in Go HTTP package

## Installation

### Core Library

First, install the core go-feed library:

```bash
go get github.com/rumendamyanov/go-feed
```

### Framework Adapters (Separate Modules)

Each framework adapter is a separate module to keep the core library dependency-free. Install only the adapters you need:

```bash
# For Gin
go get github.com/rumendamyanov/go-feed/adapters/gin

# For Echo
go get github.com/rumendamyanov/go-feed/adapters/echo

# For Fiber
go get github.com/rumendamyanov/go-feed/adapters/fiber

# For Chi
go get github.com/rumendamyanov/go-feed/adapters/chi
```

> **Note**: You don't need to install framework dependencies manually - each adapter module includes its own framework dependency.

## Gin Framework

### Basic Usage

```go
package main

import (
    "time"
    
    "github.com/gin-gonic/gin"
    "github.com/rumendamyanov/go-feed"
    "github.com/rumendamyanov/go-feed/adapters/gin"
)

func main() {
    r := gin.Default()

    // RSS feed endpoint
    r.GET("/feed.xml", ginadapter.Feed(func() *feed.Feed {
        f := feed.New()
        f.SetTitle("My Blog")
        f.SetDescription("Latest blog posts")
        f.SetLink("https://myblog.com")
        
        f.AddItem(feed.Item{
            Title:   "Hello World",
            Link:    "https://myblog.com/hello",
            PubDate: time.Now(),
        })
        
        return f
    }))

    // Atom feed endpoint
    r.GET("/feed.atom", ginadapter.AtomFeed(func() *feed.Feed {
        // Same feed generation logic
        return createFeed()
    }))

    // Dynamic format endpoint
    r.GET("/feed", ginadapter.FeedWithFormat(func() *feed.Feed {
        return createFeed()
    }))

    r.Run(":8080")
}

func createFeed() *feed.Feed {
    f := feed.New()
    f.SetTitle("My Blog")
    f.SetDescription("Latest blog posts")
    f.SetLink("https://myblog.com")
    
    // Add your items here
    return f
}
```

### Database Integration with Gin

```go
func feedHandler(db *gorm.DB) gin.HandlerFunc {
    return ginadapter.Feed(func() *feed.Feed {
        f := feed.New()
        f.SetTitle("Blog Posts")
        f.SetDescription("Latest blog posts")
        f.SetLink("https://example.com")
        
        var posts []Post
        db.Where("published = ?", true).
           Order("created_at DESC").
           Limit(20).
           Find(&posts)
        
        for _, post := range posts {
            f.AddItem(feed.Item{
                Title:       post.Title,
                Description: post.Excerpt,
                Link:        fmt.Sprintf("https://example.com/posts/%s", post.Slug),
                PubDate:     post.CreatedAt,
                Categories:  strings.Split(post.Tags, ","),
            })
        }
        
        return f
    })
}
```

## Fiber Framework

### Basic Usage

```go
package main

import (
    "time"
    
    "github.com/gofiber/fiber/v2"
    "github.com/rumendamyanov/go-feed"
    "github.com/rumendamyanov/go-feed/adapters/fiber"
)

func main() {
    app := fiber.New()

    // RSS feed endpoint
    app.Get("/feed.xml", fiberadapter.Feed(func() *feed.Feed {
        f := feed.New()
        f.SetTitle("My Site")
        f.SetDescription("Latest updates")
        f.SetLink("https://mysite.com")
        
        f.AddItem(feed.Item{
            Title:   "Welcome",
            Link:    "https://mysite.com/welcome",
            PubDate: time.Now(),
        })
        
        return f
    }))

    // Atom feed endpoint  
    app.Get("/feed.atom", fiberadapter.AtomFeed(createFeed))

    // Dynamic format endpoint
    app.Get("/feed", fiberadapter.FeedWithFormat(createFeed))

    app.Listen(":8080")
}
```

### Middleware Integration

```go
func main() {
    app := fiber.New()

    // Add caching middleware
    app.Use("/feed*", cache.New(cache.Config{
        Expiration: 15 * time.Minute,
    }))

    // Add CORS if needed
    app.Use("/feed*", cors.New())

    // Feed endpoints
    app.Get("/feed.xml", fiberadapter.Feed(createFeed))
    
    app.Listen(":8080")
}
```

## Echo Framework

### Basic Usage

```go
package main

import (
    "time"
    
    "github.com/labstack/echo/v4"
    "github.com/rumendamyanov/go-feed"
    "github.com/rumendamyanov/go-feed/adapters/echo"
)

func main() {
    e := echo.New()

    // RSS feed endpoint
    e.GET("/feed.xml", echoadapter.Feed(func() *feed.Feed {
        f := feed.New()
        f.SetTitle("News Site")
        f.SetDescription("Latest news")
        f.SetLink("https://news.example.com")
        
        f.AddItem(feed.Item{
            Title:   "Breaking News",
            Link:    "https://news.example.com/breaking",
            PubDate: time.Now(),
        })
        
        return f
    }))

    e.Start(":8080")
}
```

### Custom Handler with Context

```go
func feedHandler(c echo.Context) error {
    // Get user preferences from context
    userID := c.Get("user_id").(string)
    
    f := feed.New()
    f.SetTitle(fmt.Sprintf("Personalized Feed for %s", userID))
    
    // Generate personalized content
    items := getPersonalizedItems(userID)
    f.AddItems(items)
    
    rss, err := f.RSS()
    if err != nil {
        return c.JSON(500, map[string]string{"error": err.Error()})
    }
    
    c.Response().Header().Set("Content-Type", "application/xml")
    return c.Blob(200, "application/xml", rss)
}
```

## Chi Router

### Basic Usage

```go
package main

import (
    "net/http"
    "time"
    
    "github.com/go-chi/chi/v5"
    "github.com/rumendamyanov/go-feed"
)

func main() {
    r := chi.NewRouter()

    // RSS feed endpoint
    r.Get("/feed.xml", func(w http.ResponseWriter, r *http.Request) {
        f := feed.New()
        f.SetTitle("My API")
        f.SetDescription("API updates")
        f.SetLink("https://api.example.com")
        
        f.AddItem(feed.Item{
            Title:   "API v2 Released",
            Link:    "https://api.example.com/v2",
            PubDate: time.Now(),
        })
        
        rss, err := f.RSS()
        if err != nil {
            http.Error(w, err.Error(), http.StatusInternalServerError)
            return
        }
        
        w.Header().Set("Content-Type", "application/xml")
        w.Write(rss)
    })

    http.ListenAndServe(":8080", r)
}
```

### Subrouter for Feeds

```go
func main() {
    r := chi.NewRouter()

    // Feed subrouter
    r.Route("/feeds", func(r chi.Router) {
        r.Get("/blog.xml", blogFeedHandler)
        r.Get("/news.xml", newsFeedHandler)
        r.Get("/podcast.xml", podcastFeedHandler)
    })

    http.ListenAndServe(":8080", r)
}

func blogFeedHandler(w http.ResponseWriter, r *http.Request) {
    f := createBlogFeed()
    serveFeed(w, f)
}

func serveFeed(w http.ResponseWriter, f *feed.Feed) {
    rss, err := f.RSS()
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    
    w.Header().Set("Content-Type", "application/xml")
    w.Write(rss)
}
```

## Standard net/http

### Basic Handler

```go
package main

import (
    "net/http"
    "time"
    
    "github.com/rumendamyanov/go-feed"
)

func feedHandler(w http.ResponseWriter, r *http.Request) {
    f := feed.New()
    f.SetTitle("Standard HTTP Feed")
    f.SetDescription("Using standard net/http")
    f.SetLink("https://example.com")
    
    f.AddItem(feed.Item{
        Title:   "Hello HTTP",
        Link:    "https://example.com/hello",
        PubDate: time.Now(),
    })
    
    rss, err := f.RSS()
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    
    w.Header().Set("Content-Type", "application/xml")
    w.Write(rss)
}

func main() {
    http.HandleFunc("/feed.xml", feedHandler)
    http.ListenAndServe(":8080", nil)
}
```

### Format Negotiation

```go
func feedHandler(w http.ResponseWriter, r *http.Request) {
    format := r.URL.Query().Get("format")
    if format == "" {
        format = "rss" // default
    }
    
    f := createFeed()
    
    switch format {
    case "atom":
        atom, err := f.Atom()
        if err != nil {
            http.Error(w, err.Error(), http.StatusInternalServerError)
            return
        }
        w.Header().Set("Content-Type", "application/atom+xml")
        w.Write(atom)
        
    case "rss":
    default:
        rss, err := f.RSS()
        if err != nil {
            http.Error(w, err.Error(), http.StatusInternalServerError)
            return
        }
        w.Header().Set("Content-Type", "application/xml")
        w.Write(rss)
    }
}
```

## Error Handling Best Practices

### Graceful Error Handling

```go
func safeFeedHandler() gin.HandlerFunc {
    return func(c *gin.Context) {
        defer func() {
            if r := recover(); r != nil {
                c.JSON(500, gin.H{"error": "Internal server error"})
            }
        }()
        
        f, err := generateFeed()
        if err != nil {
            c.JSON(500, gin.H{"error": "Failed to generate feed"})
            return
        }
        
        rss, err := f.RSS()
        if err != nil {
            c.JSON(500, gin.H{"error": "Failed to generate RSS"})
            return
        }
        
        c.Header("Content-Type", "application/xml")
        c.Data(200, "application/xml", rss)
    }
}
```

### Validation

```go
func validateFeed(f *feed.Feed) error {
    if f.GetTitle() == "" {
        return errors.New("feed title is required")
    }
    if len(f.GetItems()) == 0 {
        return errors.New("feed must contain at least one item")
    }
    return nil
}
```

## Caching Integration

### In-Memory Caching

```go
var feedCache = make(map[string]CachedFeed)
var cacheMutex sync.RWMutex

type CachedFeed struct {
    Data      []byte
    ExpiresAt time.Time
}

func cachedFeedHandler() gin.HandlerFunc {
    return func(c *gin.Context) {
        cacheKey := "main-feed"
        
        cacheMutex.RLock()
        cached, exists := feedCache[cacheKey]
        cacheMutex.RUnlock()
        
        if exists && time.Now().Before(cached.ExpiresAt) {
            c.Header("Content-Type", "application/xml")
            c.Data(200, "application/xml", cached.Data)
            return
        }
        
        // Generate fresh feed
        f := generateFeed()
        rss, err := f.RSS()
        if err != nil {
            c.JSON(500, gin.H{"error": err.Error()})
            return
        }
        
        // Cache the result
        cacheMutex.Lock()
        feedCache[cacheKey] = CachedFeed{
            Data:      rss,
            ExpiresAt: time.Now().Add(15 * time.Minute),
        }
        cacheMutex.Unlock()
        
        c.Header("Content-Type", "application/xml")
        c.Data(200, "application/xml", rss)
    }
}
```

## Testing Framework Integration

### Unit Testing

```go
func TestGinFeedHandler(t *testing.T) {
    gin.SetMode(gin.TestMode)
    
    router := gin.New()
    router.GET("/feed.xml", ginadapter.Feed(func() *feed.Feed {
        f := feed.New()
        f.SetTitle("Test Feed")
        f.SetDescription("Test Description")
        f.SetLink("https://test.com")
        return f
    }))
    
    w := httptest.NewRecorder()
    req, _ := http.NewRequest("GET", "/feed.xml", nil)
    router.ServeHTTP(w, req)
    
    assert.Equal(t, 200, w.Code)
    assert.Equal(t, "application/xml", w.Header().Get("Content-Type"))
    assert.Contains(t, w.Body.String(), "<title>Test Feed</title>")
}
```

## Next Steps

- 🎯 Read [Best Practices](Best-Practices) for production tips
- 📚 Check out the [examples](../blob/master/examples/) directory for complete working examples
- 🔧 Learn about [Advanced Usage](Advanced-Usage) for rich content features
