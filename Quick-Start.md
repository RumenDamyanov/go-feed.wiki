# Quick Start Guide

Get up and running with go-feed in just a few minutes!

## Installation

First, install the go-feed module:

```bash
go get github.com/rumendamyanov/go-feed
```

## Basic Feed Generation

Create your first feed in three simple steps:

### Step 1: Create a Feed

```go
package main

import (
    "github.com/rumendamyanov/go-feed"
)

func main() {
    // Create a new feed
    f := feed.New()
}
```

### Step 2: Set Feed Metadata

```go
// Set basic feed information
f.SetTitle("My Blog")
f.SetDescription("Latest posts from my blog")
f.SetLink("https://myblog.com")
f.SetLanguage("en-us")
```

### Step 3: Add Items and Generate

```go
import "time"

// Add a feed item
f.AddItem(feed.Item{
    Title:       "My First Post",
    Description: "This is my very first blog post!",
    Link:        "https://myblog.com/posts/first-post",
    Author:      "me@myblog.com",
    PubDate:     time.Now(),
})

// Generate RSS XML
rssXML, err := f.RSS()
if err != nil {
    panic(err)
}

// Now you have RSS XML as []byte
fmt.Println(string(rssXML))
```

## Complete Example

Here's a complete working example:

```go
package main

import (
    "fmt"
    "time"

    "github.com/rumendamyanov/go-feed"
)

func main() {
    // Create feed
    f := feed.New()
    
    // Set metadata
    f.SetTitle("Tech News")
    f.SetDescription("Latest technology news and updates")
    f.SetLink("https://technews.example.com")
    f.SetLanguage("en-us")
    
    // Add some items
    f.AddItem(feed.Item{
        Title:       "Go 1.23 Released",
        Description: "The latest version of Go brings exciting new features",
        Link:        "https://technews.example.com/go-1-23-released",
        Author:      "editor@technews.example.com",
        PubDate:     time.Now(),
        Categories:  []string{"programming", "go", "release"},
    })
    
    f.AddItem(feed.Item{
        Title:       "AI Breakthrough",
        Description: "New developments in artificial intelligence",
        Link:        "https://technews.example.com/ai-breakthrough",
        Author:      "ai-reporter@technews.example.com",
        PubDate:     time.Now().Add(-24 * time.Hour),
        Categories:  []string{"ai", "technology", "research"},
    })
    
    // Generate RSS
    rssXML, err := f.RSS()
    if err != nil {
        panic(err)
    }
    
    fmt.Println("Generated RSS Feed:")
    fmt.Println(string(rssXML))
    
    // You can also generate Atom
    atomXML, err := f.Atom()
    if err != nil {
        panic(err)
    }
    
    fmt.Println("\nGenerated Atom Feed:")
    fmt.Println(string(atomXML))
}
```

## Web Server Integration

To serve feeds via HTTP, integrate with your web framework:

### Standard net/http

```go
package main

import (
    "net/http"
    "time"

    "github.com/rumendamyanov/go-feed"
)

func feedHandler(w http.ResponseWriter, r *http.Request) {
    f := feed.New()
    f.SetTitle("My Site Feed")
    f.SetDescription("Latest updates")
    f.SetLink("https://mysite.com")
    
    f.AddItem(feed.Item{
        Title:   "Welcome",
        Link:    "https://mysite.com/welcome",
        PubDate: time.Now(),
    })
    
    w.Header().Set("Content-Type", "application/xml")
    rss, _ := f.RSS()
    w.Write(rss)
}

func main() {
    http.HandleFunc("/feed.xml", feedHandler)
    http.ListenAndServe(":8080", nil)
}
```

### With Framework Adapters

```go
// Gin example
import "github.com/rumendamyanov/go-feed/adapters/gin"

r.GET("/feed.xml", ginadapter.Feed(func() *feed.Feed {
    f := feed.New()
    f.SetTitle("My Site")
    // ... add items
    return f
}))
```

## Next Steps

Now that you have a basic feed working:

1. 📚 Read [Basic Usage](Basic-Usage.md) for more detailed examples
2. 🚀 Explore [Advanced Usage](Advanced-Usage.md) for rich content features
3. 🔌 Check [Framework Integration](Framework-Integration.md) for your web framework
4. 🎯 Review [Best Practices](Best-Practices.md) for production tips

## Common Patterns

### Simple Blog Feed

```go
func createBlogFeed(posts []BlogPost) *feed.Feed {
    f := feed.New()
    f.SetTitle("My Blog")
    f.SetDescription("Personal thoughts and updates")
    f.SetLink("https://myblog.com")
    
    for _, post := range posts {
        f.AddItem(feed.Item{
            Title:       post.Title,
            Description: post.Summary,
            Link:        fmt.Sprintf("https://myblog.com/posts/%s", post.Slug),
            PubDate:     post.PublishedAt,
        })
    }
    
    return f
}
```

### News Feed with Categories

```go
func createNewsFeed() *feed.Feed {
    f := feed.New()
    f.SetTitle("Daily News")
    f.SetDescription("Breaking news and updates")
    f.SetLink("https://news.example.com")
    
    f.AddItem(feed.Item{
        Title:      "Breaking: Important Update",
        Link:       "https://news.example.com/breaking-news",
        PubDate:    time.Now(),
        Categories: []string{"breaking", "politics", "urgent"},
    })
    
    return f
}
```

You're ready to start generating feeds! 🎉
