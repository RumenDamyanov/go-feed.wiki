# Advanced Usage

Explore the advanced features of go-feed for rich content and complex feed scenarios.

## Rich Content Features

### Enclosures (Media Files)

Add audio, video, or other media files to your feed items:

```go
f.AddItem(feed.Item{
    Title:       "Podcast Episode 1",
    Description: "Our first podcast episode",
    Link:        "https://example.com/episode-1",
    PubDate:     time.Now(),
    Enclosure: &feed.Enclosure{
        URL:    "https://example.com/audio/episode-1.mp3",
        Length: "15360000", // File size in bytes
        Type:   "audio/mpeg",
    },
})
```

### Multiple Enclosures

```go
f.AddItem(feed.Item{
    Title: "Multi-format Episode",
    Enclosures: []feed.Enclosure{
        {
            URL:    "https://example.com/episode.mp3",
            Length: "15360000",
            Type:   "audio/mpeg",
        },
        {
            URL:    "https://example.com/episode.ogg",
            Length: "12800000",
            Type:   "audio/ogg",
        },
    },
})
```

### Images

Add images to feed items:

```go
f.AddItem(feed.Item{
    Title: "Article with Images",
    Images: []feed.Image{
        {
            URL:    "https://example.com/images/article-hero.jpg",
            Title:  "Article Hero Image",
            Link:   "https://example.com/article",
            Width:  1200,
            Height: 600,
        },
        {
            URL:   "https://example.com/images/article-thumb.jpg",
            Title: "Article Thumbnail",
            Width: 300,
            Height: 200,
        },
    },
})
```

### Feed-Level Images

```go
// Set a main image for the entire feed
f.SetImage(feed.Image{
    URL:         "https://example.com/logo.png",
    Title:       "Site Logo",
    Link:        "https://example.com",
    Description: "Our company logo",
    Width:       200,
    Height:      100,
})
```

### Source Attribution

Reference the original source of content:

```go
f.AddItem(feed.Item{
    Title: "Shared Article",
    Source: &feed.Source{
        URL:   "https://originalblog.com/feed.xml",
        Value: "Original Blog",
    },
})
```

## Custom Elements and Extensions

### iTunes Podcast Extensions

```go
// Set iTunes-specific feed metadata
f.SetITunesAuthor("Podcast Host")
f.SetITunesSubtitle("Weekly tech discussions")
f.SetITunesSummary("In-depth conversations about technology trends")
f.SetITunesCategory("Technology")
f.SetITunesImage("https://example.com/podcast-artwork.jpg")
f.SetITunesExplicit("no")
f.SetITunesOwner("owner@example.com", "Podcast Owner")

// iTunes-specific item metadata
f.AddItem(feed.Item{
    Title:           "Episode 1",
    ITunesAuthor:    "Guest Speaker",
    ITunesSubtitle:  "Introduction to Go",
    ITunesSummary:   "We discuss the basics of Go programming",
    ITunesDuration:  "45:30",
    ITunesEpisode:   1,
    ITunesSeason:    1,
    ITunesEpisodeType: "full",
})
```

### Dublin Core Extensions

```go
f.AddItem(feed.Item{
    Title: "Academic Article",
    DCTerms: &feed.DCTerms{
        Creator:     "Dr. Jane Smith",
        Subject:     "Computer Science",
        Publisher:   "University Press",
        Rights:      "© 2025 University",
        Date:        time.Now(),
        Type:        "article",
        Format:      "text/html",
        Identifier:  "doi:10.1000/182",
        Language:    "en",
        Relation:    "https://related-article.com",
        Coverage:    "Worldwide",
    },
})
```

### Custom Namespaces

```go
// Add custom XML namespaces
f.AddNamespace("custom", "https://example.com/custom-namespace")

// Add custom elements to items
f.AddItem(feed.Item{
    Title: "Item with Custom Data",
    CustomElements: map[string]interface{}{
        "custom:rating": "5",
        "custom:price":  "$29.99",
        "custom:availability": map[string]string{
            "stock": "in-stock",
            "quantity": "50",
        },
    },
})
```

## Conditional Content

### Content Filtering

```go
func createFilteredFeed(allItems []Item, category string) *feed.Feed {
    f := feed.New()
    f.SetTitle(fmt.Sprintf("Filtered Feed - %s", category))
    
    for _, item := range allItems {
        // Only include items with specific category
        for _, cat := range item.Categories {
            if cat == category {
                f.AddItem(item)
                break
            }
        }
    }
    
    return f
}
```

### Dynamic Content

```go
func createPersonalizedFeed(userID string) *feed.Feed {
    f := feed.New()
    f.SetTitle(fmt.Sprintf("Personalized Feed for %s", userID))
    
    // Get user preferences
    prefs := getUserPreferences(userID)
    
    // Add content based on preferences
    for _, topic := range prefs.InterestedTopics {
        articles := getArticlesByTopic(topic)
        for _, article := range articles {
            f.AddItem(feed.Item{
                Title:      article.Title,
                Link:       article.URL,
                Categories: []string{topic},
                PubDate:    article.PublishedAt,
            })
        }
    }
    
    return f
}
```

## Performance Optimization

### Caching Feeds

```go
import (
    "crypto/md5"
    "fmt"
    "time"
)

type FeedCache struct {
    cache map[string]CachedFeed
    mutex sync.RWMutex
}

type CachedFeed struct {
    Data      []byte
    ExpiresAt time.Time
}

func (fc *FeedCache) GetOrGenerate(key string, generator func() *feed.Feed, ttl time.Duration) []byte {
    fc.mutex.RLock()
    cached, exists := fc.cache[key]
    fc.mutex.RUnlock()
    
    if exists && time.Now().Before(cached.ExpiresAt) {
        return cached.Data
    }
    
    // Generate fresh feed
    f := generator()
    data, _ := f.RSS()
    
    fc.mutex.Lock()
    fc.cache[key] = CachedFeed{
        Data:      data,
        ExpiresAt: time.Now().Add(ttl),
    }
    fc.mutex.Unlock()
    
    return data
}

// Usage
cache := &FeedCache{cache: make(map[string]CachedFeed)}

func feedHandler(w http.ResponseWriter, r *http.Request) {
    feedData := cache.GetOrGenerate("main-feed", func() *feed.Feed {
        return generateMainFeed()
    }, 15*time.Minute)
    
    w.Header().Set("Content-Type", "application/xml")
    w.Write(feedData)
}
```

### Lazy Loading

```go
type LazyFeed struct {
    metadata *FeedMetadata
    itemLoader func() []feed.Item
    generated *feed.Feed
}

func NewLazyFeed(metadata *FeedMetadata, loader func() []feed.Item) *LazyFeed {
    return &LazyFeed{
        metadata: metadata,
        itemLoader: loader,
    }
}

func (lf *LazyFeed) Generate() *feed.Feed {
    if lf.generated == nil {
        f := feed.New()
        f.SetTitle(lf.metadata.Title)
        f.SetDescription(lf.metadata.Description)
        f.SetLink(lf.metadata.Link)
        
        // Load items only when needed
        items := lf.itemLoader()
        f.AddItems(items)
        
        lf.generated = f
    }
    return lf.generated
}
```

### Pagination

```go
func createPaginatedFeed(page, pageSize int) *feed.Feed {
    f := feed.New()
    f.SetTitle(fmt.Sprintf("News Feed - Page %d", page))
    
    // Calculate offset
    offset := (page - 1) * pageSize
    
    // Get paginated items
    items := getItemsPaginated(offset, pageSize)
    f.AddItems(items)
    
    // Add pagination links
    if page > 1 {
        f.AddCustomElement("atom:link", map[string]string{
            "rel":  "prev",
            "href": fmt.Sprintf("https://example.com/feed?page=%d", page-1),
        })
    }
    
    if len(items) == pageSize {
        f.AddCustomElement("atom:link", map[string]string{
            "rel":  "next", 
            "href": fmt.Sprintf("https://example.com/feed?page=%d", page+1),
        })
    }
    
    return f
}
```

## Error Handling and Validation

### Custom Validation

```go
type FeedValidator struct {
    RequiredFields []string
    MaxItems       int
}

func (fv *FeedValidator) Validate(f *feed.Feed) error {
    // Check required fields
    if f.GetTitle() == "" {
        return errors.New("feed title is required")
    }
    
    if f.GetDescription() == "" {
        return errors.New("feed description is required")
    }
    
    // Check item count
    if len(f.GetItems()) > fv.MaxItems {
        return fmt.Errorf("too many items: %d (max: %d)", len(f.GetItems()), fv.MaxItems)
    }
    
    // Validate each item
    for i, item := range f.GetItems() {
        if err := fv.validateItem(item, i); err != nil {
            return fmt.Errorf("item %d: %w", i, err)
        }
    }
    
    return nil
}

func (fv *FeedValidator) validateItem(item feed.Item, index int) error {
    if item.Title == "" {
        return errors.New("item title is required")
    }
    
    if item.Link == "" {
        return errors.New("item link is required")
    }
    
    // Validate URL format
    if _, err := url.Parse(item.Link); err != nil {
        return fmt.Errorf("invalid URL: %w", err)
    }
    
    return nil
}
```

### Safe Feed Generation

```go
func SafeGenerateFeed(generator func() (*feed.Feed, error)) ([]byte, error) {
    defer func() {
        if r := recover(); r != nil {
            log.Printf("Feed generation panic: %v", r)
        }
    }()
    
    f, err := generator()
    if err != nil {
        return nil, fmt.Errorf("failed to generate feed: %w", err)
    }
    
    // Validate before output
    validator := &FeedValidator{MaxItems: 100}
    if err := validator.Validate(f); err != nil {
        return nil, fmt.Errorf("feed validation failed: %w", err)
    }
    
    // Generate output
    rss, err := f.RSS()
    if err != nil {
        return nil, fmt.Errorf("failed to generate RSS: %w", err)
    }
    
    return rss, nil
}
```

## Content Transformation

### Markdown to HTML

```go
import "github.com/russross/blackfriday/v2"

func createMarkdownFeed(posts []MarkdownPost) *feed.Feed {
    f := feed.New()
    f.SetTitle("Markdown Blog")
    
    for _, post := range posts {
        // Convert markdown to HTML
        htmlContent := blackfriday.Run([]byte(post.Content))
        
        f.AddItem(feed.Item{
            Title:       post.Title,
            Description: string(htmlContent),
            Link:        post.URL,
            PubDate:     post.PublishedAt,
        })
    }
    
    return f
}
```

### Content Truncation

```go
func truncateDescription(content string, maxLength int) string {
    if len(content) <= maxLength {
        return content
    }
    
    // Find last space before maxLength
    truncated := content[:maxLength]
    if lastSpace := strings.LastIndex(truncated, " "); lastSpace > 0 {
        truncated = truncated[:lastSpace]
    }
    
    return truncated + "..."
}

func createTruncatedFeed() *feed.Feed {
    f := feed.New()
    
    for _, article := range articles {
        f.AddItem(feed.Item{
            Title:       article.Title,
            Description: truncateDescription(article.Content, 300),
            Link:        article.URL,
        })
    }
    
    return f
}
```

## Integration Patterns

### Database Integration

```go
func createDatabaseFeed(db *sql.DB) (*feed.Feed, error) {
    f := feed.New()
    f.SetTitle("Database Feed")
    
    rows, err := db.Query(`
        SELECT title, description, url, author, published_at, categories
        FROM articles 
        WHERE published = true 
        ORDER BY published_at DESC 
        LIMIT 20
    `)
    if err != nil {
        return nil, err
    }
    defer rows.Close()
    
    for rows.Next() {
        var item feed.Item
        var categoriesJSON string
        
        err := rows.Scan(
            &item.Title,
            &item.Description,
            &item.Link,
            &item.Author,
            &item.PubDate,
            &categoriesJSON,
        )
        if err != nil {
            return nil, err
        }
        
        // Parse categories from JSON
        json.Unmarshal([]byte(categoriesJSON), &item.Categories)
        
        f.AddItem(item)
    }
    
    return f, nil
}
```

### API Integration

```go
func createAPIFeed(apiClient *APIClient) (*feed.Feed, error) {
    f := feed.New()
    f.SetTitle("API Feed")
    
    // Fetch data from external API
    response, err := apiClient.GetArticles(APIRequest{
        Limit:  20,
        Status: "published",
    })
    if err != nil {
        return nil, err
    }
    
    for _, article := range response.Articles {
        f.AddItem(feed.Item{
            Title:       article.Title,
            Description: article.Summary,
            Link:        article.URL,
            Author:      article.Author.Email,
            PubDate:     article.PublishedAt,
            Categories:  article.Tags,
        })
    }
    
    return f, nil
}
```

## Testing Advanced Features

```go
func TestAdvancedFeed(t *testing.T) {
    f := feed.New()
    f.SetTitle("Test Feed")
    
    // Test item with enclosure
    f.AddItem(feed.Item{
        Title: "Podcast Episode",
        Enclosure: &feed.Enclosure{
            URL:    "https://example.com/audio.mp3",
            Length: "1048576",
            Type:   "audio/mpeg",
        },
    })
    
    // Generate and validate
    rss, err := f.RSS()
    assert.NoError(t, err)
    assert.Contains(t, string(rss), `<enclosure`)
    assert.Contains(t, string(rss), `url="https://example.com/audio.mp3"`)
    assert.Contains(t, string(rss), `type="audio/mpeg"`)
}
```

## Next Steps

- 🔌 Learn about [Framework Integration](Framework-Integration) for web framework adapters
- 🎯 Read [Best Practices](Best-Practices) for production tips and performance optimization
