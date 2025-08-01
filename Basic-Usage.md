# Basic Usage

Learn the core functionality of go-feed with practical examples.

## Creating a Feed

### Basic Feed Creation

```go
import "github.com/rumendamyanov/go-feed"

// Create a new feed
f := feed.New()
```

### Feed Metadata

Set essential feed information:

```go
f.SetTitle("My Feed Title")
f.SetDescription("A description of what this feed contains")
f.SetLink("https://example.com")
f.SetLanguage("en-us")
f.SetCopyright("© 2025 Example Corp")
f.SetManagingEditor("editor@example.com (Editor Name)")
f.SetWebmaster("webmaster@example.com (Webmaster Name)")
f.SetTTL(60) // Cache for 60 minutes
```

## Adding Items

### Simple Item Addition

```go
import "time"

// Add with the Add() method (simple)
f.Add(
    "Article Title",                    // title
    "This is the article description",  // description
    "https://example.com/article",      // link
    "author@example.com",               // author
    time.Now(),                         // pubDate
)
```

### Detailed Item Addition

```go
// Add with the AddItem() method (full control)
f.AddItem(feed.Item{
    Title:       "Complete Article",
    Description: "This article has all the details",
    Link:        "https://example.com/complete-article",
    Author:      "author@example.com (Author Name)",
    PubDate:     time.Now(),
    GUID:        "https://example.com/complete-article", // Unique identifier
    Categories:  []string{"technology", "programming", "go"},
})
```

### Batch Item Addition

```go
items := []feed.Item{
    {
        Title: "First Article",
        Link:  "https://example.com/first",
        PubDate: time.Now(),
    },
    {
        Title: "Second Article", 
        Link:  "https://example.com/second",
        PubDate: time.Now().Add(-1 * time.Hour),
    },
}

f.AddItems(items)
```

## Item Properties

### Required Properties

```go
feed.Item{
    Title:   "Article Title",      // Required
    Link:    "https://example.com", // Required
    PubDate: time.Now(),           // Recommended
}
```

### Optional Properties

```go
feed.Item{
    Title:       "Full Article",
    Description: "Article content or summary",
    Link:        "https://example.com/article",
    Author:      "author@example.com (Author Name)",
    PubDate:     time.Now(),
    GUID:        "unique-identifier-for-this-item",
    Categories:  []string{"category1", "category2"},
    Comments:    "https://example.com/article#comments",
    Source: &feed.Source{
        URL:   "https://source.example.com/feed.xml",
        Value: "Source Feed Name",
    },
}
```

## Output Formats

### RSS 2.0

```go
rssBytes, err := f.RSS()
if err != nil {
    // Handle error
}

// rssBytes is []byte containing XML
fmt.Println(string(rssBytes))
```

### Atom 1.0

```go
atomBytes, err := f.Atom()
if err != nil {
    // Handle error
}

// atomBytes is []byte containing XML
fmt.Println(string(atomBytes))
```

## Working with Time

### Setting Publication Dates

```go
import "time"

// Current time
f.AddItem(feed.Item{
    Title:   "Latest Post",
    PubDate: time.Now(),
})

// Specific time
pubTime := time.Date(2025, 1, 15, 14, 30, 0, 0, time.UTC)
f.AddItem(feed.Item{
    Title:   "Scheduled Post",
    PubDate: pubTime,
})

// Relative time
f.AddItem(feed.Item{
    Title:   "Yesterday's Post",
    PubDate: time.Now().Add(-24 * time.Hour),
})
```

### Time Formatting

The feed automatically formats times according to RFC 822 (RSS) and RFC 3339 (Atom) standards.

## Categories and Tags

### Single Category

```go
f.AddItem(feed.Item{
    Title:      "Programming Article",
    Categories: []string{"programming"},
})
```

### Multiple Categories

```go
f.AddItem(feed.Item{
    Title:      "Go Programming Tutorial",
    Categories: []string{"programming", "go", "tutorial", "beginner"},
})
```

### Hierarchical Categories

```go
f.AddItem(feed.Item{
    Title:      "Advanced Go Concepts",
    Categories: []string{"programming/go", "advanced", "best-practices"},
})
```

## Author Information

### Simple Author

```go
f.AddItem(feed.Item{
    Title:  "My Article",
    Author: "author@example.com",
})
```

### Author with Name

```go
f.AddItem(feed.Item{
    Title:  "My Article",
    Author: "author@example.com (John Doe)",
})
```

## Feed Validation

### Checking Required Fields

```go
// The feed will automatically validate when generating output
rss, err := f.RSS()
if err != nil {
    // Handle validation errors
    fmt.Printf("Feed validation error: %v\n", err)
}
```

### Manual Validation

```go
// Check if feed has minimum required data
if f.GetTitle() == "" {
    fmt.Println("Warning: Feed title is empty")
}

if len(f.GetItems()) == 0 {
    fmt.Println("Warning: Feed has no items")
}
```

## Error Handling

### Common Errors

```go
// Missing required fields
f := feed.New()
// Don't set title or other required fields
_, err := f.RSS()
if err != nil {
    fmt.Printf("Error: %v\n", err) // Will report missing required fields
}

// Invalid URLs
f.AddItem(feed.Item{
    Title: "Test",
    Link:  "not-a-valid-url", // Invalid URL
})
```

### Best Practices for Error Handling

```go
func generateFeed() ([]byte, error) {
    f := feed.New()
    
    // Set required fields
    f.SetTitle("My Feed")
    f.SetDescription("My feed description")
    f.SetLink("https://example.com")
    
    // Add items with error checking
    if err := addFeedItems(f); err != nil {
        return nil, fmt.Errorf("failed to add feed items: %w", err)
    }
    
    // Generate output
    rss, err := f.RSS()
    if err != nil {
        return nil, fmt.Errorf("failed to generate RSS: %w", err)
    }
    
    return rss, nil
}
```

## Real-World Examples

### Blog Feed

```go
func createBlogFeed(posts []BlogPost) (*feed.Feed, error) {
    f := feed.New()
    
    f.SetTitle("My Programming Blog")
    f.SetDescription("Thoughts on programming and technology")
    f.SetLink("https://myblog.com")
    f.SetLanguage("en-us")
    f.SetCopyright("© 2025 My Blog")
    
    for _, post := range posts {
        f.AddItem(feed.Item{
            Title:       post.Title,
            Description: post.Excerpt,
            Link:        fmt.Sprintf("https://myblog.com/posts/%s", post.Slug),
            Author:      "me@myblog.com (My Name)",
            PubDate:     post.PublishedAt,
            Categories:  post.Tags,
            GUID:        post.UUID,
        })
    }
    
    return f, nil
}
```

### News Feed

```go
func createNewsFeed(articles []NewsArticle) (*feed.Feed, error) {
    f := feed.New()
    
    f.SetTitle("Daily News")
    f.SetDescription("Breaking news and daily updates")
    f.SetLink("https://news.example.com")
    f.SetLanguage("en-us")
    f.SetManagingEditor("editor@news.example.com (News Editor)")
    f.SetTTL(15) // Update every 15 minutes
    
    for _, article := range articles {
        categories := []string{article.Section}
        if article.Breaking {
            categories = append(categories, "breaking")
        }
        
        f.AddItem(feed.Item{
            Title:       article.Headline,
            Description: article.Summary,
            Link:        article.URL,
            Author:      fmt.Sprintf("%s (%s)", article.AuthorEmail, article.AuthorName),
            PubDate:     article.PublishedAt,
            Categories:  categories,
            GUID:        article.ID,
        })
    }
    
    return f, nil
}
```

### Podcast Feed

```go
func createPodcastFeed(episodes []PodcastEpisode) (*feed.Feed, error) {
    f := feed.New()
    
    f.SetTitle("My Podcast")
    f.SetDescription("Weekly discussions about technology")
    f.SetLink("https://mypodcast.com")
    f.SetLanguage("en-us")
    f.SetCopyright("© 2025 My Podcast")
    
    for _, episode := range episodes {
        f.AddItem(feed.Item{
            Title:       episode.Title,
            Description: episode.Description,
            Link:        episode.WebURL,
            Author:      "host@mypodcast.com (Podcast Host)",
            PubDate:     episode.PublishedAt,
            GUID:        episode.ID,
            Enclosure: &feed.Enclosure{
                URL:    episode.AudioURL,
                Length: fmt.Sprintf("%d", episode.FileSize),
                Type:   "audio/mpeg",
            },
        })
    }
    
    return f, nil
}
```

## Next Steps

- 🚀 Learn about [Advanced Usage](Advanced-Usage) for rich content features
- 🔌 Explore [Framework Integration](Framework-Integration) for web framework adapters
- 🎯 Read [Best Practices](Best-Practices) for production tips
