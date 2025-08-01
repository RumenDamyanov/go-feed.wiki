# Best Practices

Production-ready tips and recommendations for using go-feed effectively.

## Performance Optimization

### Caching Strategies

#### 1. In-Memory Caching

```go
type FeedCache struct {
    cache map[string]CacheEntry
    mutex sync.RWMutex
    ttl   time.Duration
}

type CacheEntry struct {
    Data      []byte
    ExpiresAt time.Time
}

func NewFeedCache(ttl time.Duration) *FeedCache {
    return &FeedCache{
        cache: make(map[string]CacheEntry),
        ttl:   ttl,
    }
}

func (fc *FeedCache) Get(key string) ([]byte, bool) {
    fc.mutex.RLock()
    defer fc.mutex.RUnlock()
    
    entry, exists := fc.cache[key]
    if !exists || time.Now().After(entry.ExpiresAt) {
        return nil, false
    }
    
    return entry.Data, true
}

func (fc *FeedCache) Set(key string, data []byte) {
    fc.mutex.Lock()
    defer fc.mutex.Unlock()
    
    fc.cache[key] = CacheEntry{
        Data:      data,
        ExpiresAt: time.Now().Add(fc.ttl),
    }
}

// Usage
cache := NewFeedCache(15 * time.Minute)

func feedHandler(w http.ResponseWriter, r *http.Request) {
    cacheKey := "main-feed"
    
    if cached, found := cache.Get(cacheKey); found {
        w.Header().Set("Content-Type", "application/xml")
        w.Write(cached)
        return
    }
    
    // Generate fresh feed
    f := generateFeed()
    rss, err := f.RSS()
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    
    cache.Set(cacheKey, rss)
    
    w.Header().Set("Content-Type", "application/xml")
    w.Write(rss)
}
```

#### 2. Redis Caching

```go
import "github.com/go-redis/redis/v8"

type RedisFeedCache struct {
    client *redis.Client
    ttl    time.Duration
}

func NewRedisFeedCache(client *redis.Client, ttl time.Duration) *RedisFeedCache {
    return &RedisFeedCache{
        client: client,
        ttl:    ttl,
    }
}

func (rfc *RedisFeedCache) Get(ctx context.Context, key string) ([]byte, error) {
    return rfc.client.Get(ctx, key).Bytes()
}

func (rfc *RedisFeedCache) Set(ctx context.Context, key string, data []byte) error {
    return rfc.client.Set(ctx, key, data, rfc.ttl).Err()
}
```

### Database Query Optimization

#### 1. Efficient Queries

```go
// Good: Limit results and use indexes
func getFeedItems(db *sql.DB) ([]feed.Item, error) {
    rows, err := db.Query(`
        SELECT id, title, description, url, author, published_at, categories
        FROM articles 
        WHERE published = true 
        AND published_at <= NOW()
        ORDER BY published_at DESC 
        LIMIT 20
    `)
    if err != nil {
        return nil, err
    }
    defer rows.Close()
    
    var items []feed.Item
    for rows.Next() {
        var item feed.Item
        var categoriesJSON string
        
        err := rows.Scan(
            &item.GUID,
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
        
        json.Unmarshal([]byte(categoriesJSON), &item.Categories)
        items = append(items, item)
    }
    
    return items, nil
}
```

#### 2. Connection Pooling

```go
func setupDB() *sql.DB {
    db, err := sql.Open("postgres", dsn)
    if err != nil {
        panic(err)
    }
    
    // Configure connection pool
    db.SetMaxOpenConns(25)
    db.SetMaxIdleConns(25)
    db.SetConnMaxLifetime(5 * time.Minute)
    
    return db
}
```

### Lazy Loading

```go
type LazyFeedGenerator struct {
    metadata *FeedMetadata
    itemLoader func() ([]feed.Item, error)
    cache    *FeedCache
}

func (lfg *LazyFeedGenerator) Generate() (*feed.Feed, error) {
    cacheKey := fmt.Sprintf("feed:%s", lfg.metadata.ID)
    
    if cached, found := lfg.cache.Get(cacheKey); found {
        // Deserialize cached feed
        return deserializeFeed(cached)
    }
    
    f := feed.New()
    f.SetTitle(lfg.metadata.Title)
    f.SetDescription(lfg.metadata.Description)
    f.SetLink(lfg.metadata.Link)
    
    // Load items only when needed
    items, err := lfg.itemLoader()
    if err != nil {
        return nil, err
    }
    
    f.AddItems(items)
    
    // Cache the result
    serialized, _ := serializeFeed(f)
    lfg.cache.Set(cacheKey, serialized)
    
    return f, nil
}
```

## Error Handling

### Graceful Degradation

```go
func robustFeedHandler(w http.ResponseWriter, r *http.Request) {
    defer func() {
        if r := recover(); r != nil {
            log.Printf("Feed generation panic: %v", r)
            http.Error(w, "Internal server error", http.StatusInternalServerError)
        }
    }()
    
    f, err := generateFeedWithFallback()
    if err != nil {
        log.Printf("Feed generation error: %v", err)
        // Serve cached or minimal feed
        serveFallbackFeed(w, r)
        return
    }
    
    rss, err := f.RSS()
    if err != nil {
        log.Printf("RSS generation error: %v", err)
        serveFallbackFeed(w, r)
        return
    }
    
    w.Header().Set("Content-Type", "application/xml")
    w.Write(rss)
}

func generateFeedWithFallback() (*feed.Feed, error) {
    // Try primary data source
    if f, err := generateFromPrimarySource(); err == nil {
        return f, nil
    }
    
    // Try backup data source
    if f, err := generateFromBackupSource(); err == nil {
        return f, nil
    }
    
    // Return minimal feed
    return generateMinimalFeed(), nil
}

func serveFallbackFeed(w http.ResponseWriter, r *http.Request) {
    // Serve a cached feed or a basic "service unavailable" feed
    f := feed.New()
    f.SetTitle("Service Temporarily Unavailable")
    f.SetDescription("The feed service is temporarily unavailable")
    f.SetLink("https://example.com")
    
    rss, _ := f.RSS()
    w.Header().Set("Content-Type", "application/xml")
    w.Write(rss)
}
```

### Input Validation

```go
func validateFeedInput(title, description, link string) error {
    if strings.TrimSpace(title) == "" {
        return errors.New("title cannot be empty")
    }
    
    if strings.TrimSpace(description) == "" {
        return errors.New("description cannot be empty")
    }
    
    if _, err := url.Parse(link); err != nil {
        return fmt.Errorf("invalid URL: %w", err)
    }
    
    return nil
}

func validateItem(item feed.Item) error {
    if strings.TrimSpace(item.Title) == "" {
        return errors.New("item title cannot be empty")
    }
    
    if _, err := url.Parse(item.Link); err != nil {
        return fmt.Errorf("invalid item URL: %w", err)
    }
    
    if item.PubDate.IsZero() {
        return errors.New("item publication date is required")
    }
    
    return nil
}
```

## Content Management

### Content Sanitization

```go
import "html"

func sanitizeContent(content string) string {
    // Escape HTML entities
    content = html.EscapeString(content)
    
    // Remove or replace problematic characters
    content = strings.ReplaceAll(content, "\x00", "")
    
    // Truncate if too long
    if len(content) > 10000 {
        content = content[:9997] + "..."
    }
    
    return content
}

func createSanitizedItem(title, description, link, author string, pubDate time.Time) feed.Item {
    return feed.Item{
        Title:       sanitizeContent(title),
        Description: sanitizeContent(description),
        Link:        link,
        Author:      sanitizeContent(author),
        PubDate:     pubDate,
    }
}
```

### Content Truncation

```go
func truncateDescription(content string, maxLength int) string {
    if len(content) <= maxLength {
        return content
    }
    
    // Try to truncate at word boundary
    truncated := content[:maxLength]
    if lastSpace := strings.LastIndex(truncated, " "); lastSpace > maxLength/2 {
        truncated = truncated[:lastSpace]
    }
    
    return truncated + "..."
}

func truncateToSentences(content string, maxSentences int) string {
    sentences := strings.Split(content, ". ")
    if len(sentences) <= maxSentences {
        return content
    }
    
    return strings.Join(sentences[:maxSentences], ". ") + "."
}
```

## Security Considerations

### URL Validation

```go
import "net/url"

func validateURL(rawURL string) error {
    u, err := url.Parse(rawURL)
    if err != nil {
        return fmt.Errorf("invalid URL: %w", err)
    }
    
    // Check scheme
    if u.Scheme != "http" && u.Scheme != "https" {
        return errors.New("URL must use HTTP or HTTPS")
    }
    
    // Check for localhost in production
    if isProduction() && (u.Hostname() == "localhost" || u.Hostname() == "127.0.0.1") {
        return errors.New("localhost URLs not allowed in production")
    }
    
    return nil
}
```

### Content Security

```go
import "regexp"

var (
    // Allow only safe HTML tags in descriptions
    allowedTagsRegex = regexp.MustCompile(`<(?:p|br|strong|em|a href="[^"]*"|ul|ol|li)>|</(?:p|strong|em|a|ul|ol|li)>`)
    scriptTagRegex   = regexp.MustCompile(`<script[^>]*>.*?</script>`)
)

func sanitizeHTML(content string) string {
    // Remove script tags
    content = scriptTagRegex.ReplaceAllString(content, "")
    
    // Remove potentially dangerous attributes
    content = removeAttributes(content, []string{"onclick", "onload", "onerror"})
    
    return content
}

func removeAttributes(content string, attrs []string) string {
    for _, attr := range attrs {
        re := regexp.MustCompile(fmt.Sprintf(`%s="[^"]*"`, attr))
        content = re.ReplaceAllString(content, "")
    }
    return content
}
```

## Monitoring and Logging

### Request Logging

```go
func loggedFeedHandler(handler http.HandlerFunc) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        
        // Create a response writer that captures status
        wrapped := &responseWriter{ResponseWriter: w, statusCode: 200}
        
        handler(wrapped, r)
        
        duration := time.Since(start)
        
        log.Printf(
            "%s %s %d %v %s",
            r.Method,
            r.URL.Path,
            wrapped.statusCode,
            duration,
            r.UserAgent(),
        )
    }
}

type responseWriter struct {
    http.ResponseWriter
    statusCode int
}

func (rw *responseWriter) WriteHeader(code int) {
    rw.statusCode = code
    rw.ResponseWriter.WriteHeader(code)
}
```

### Performance Metrics

```go
import "github.com/prometheus/client_golang/prometheus"

var (
    feedGenerationDuration = prometheus.NewHistogramVec(
        prometheus.HistogramOpts{
            Name: "feed_generation_duration_seconds",
            Help: "Duration of feed generation",
        },
        []string{"format", "status"},
    )
    
    feedCacheHits = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: "feed_cache_hits_total",
            Help: "Number of feed cache hits",
        },
        []string{"cache_type"},
    )
)

func monitoredFeedHandler(w http.ResponseWriter, r *http.Request) {
    timer := prometheus.NewTimer(feedGenerationDuration.WithLabelValues("rss", "success"))
    defer timer.ObserveDuration()
    
    cacheKey := "main-feed"
    if cached, found := cache.Get(cacheKey); found {
        feedCacheHits.WithLabelValues("memory").Inc()
        w.Header().Set("Content-Type", "application/xml")
        w.Write(cached)
        return
    }
    
    // Generate feed...
}
```

## Production Deployment

### Environment Configuration

```go
type Config struct {
    CacheTTL        time.Duration `env:"CACHE_TTL" envDefault:"15m"`
    MaxItems        int           `env:"MAX_ITEMS" envDefault:"50"`
    DatabaseURL     string        `env:"DATABASE_URL" envDefault:""`
    RedisURL        string        `env:"REDIS_URL" envDefault:""`
    Production      bool          `env:"PRODUCTION" envDefault:"false"`
    LogLevel        string        `env:"LOG_LEVEL" envDefault:"info"`
}

func loadConfig() (*Config, error) {
    cfg := &Config{}
    if err := env.Parse(cfg); err != nil {
        return nil, err
    }
    return cfg, nil
}
```

### Health Checks

```go
func healthCheckHandler(w http.ResponseWriter, r *http.Request) {
    checks := map[string]string{
        "database": checkDatabase(),
        "cache":    checkCache(),
        "feeds":    checkFeedGeneration(),
    }
    
    allHealthy := true
    for _, status := range checks {
        if status != "ok" {
            allHealthy = false
            break
        }
    }
    
    if allHealthy {
        w.WriteHeader(http.StatusOK)
    } else {
        w.WriteHeader(http.StatusServiceUnavailable)
    }
    
    json.NewEncoder(w).Encode(checks)
}

func checkFeedGeneration() string {
    f := feed.New()
    f.SetTitle("Health Check")
    f.SetDescription("Test feed")
    f.SetLink("https://example.com")
    
    _, err := f.RSS()
    if err != nil {
        return "error"
    }
    
    return "ok"
}
```

### Rate Limiting

```go
import "golang.org/x/time/rate"

func rateLimitedHandler(handler http.HandlerFunc) http.HandlerFunc {
    limiter := rate.NewLimiter(rate.Limit(10), 100) // 10 requests per second, burst of 100
    
    return func(w http.ResponseWriter, r *http.Request) {
        if !limiter.Allow() {
            http.Error(w, "Rate limit exceeded", http.StatusTooManyRequests)
            return
        }
        
        handler(w, r)
    }
}
```

## Testing Best Practices

### Comprehensive Testing

```go
func TestFeedGeneration(t *testing.T) {
    tests := []struct {
        name     string
        feed     *feed.Feed
        wantErr  bool
        contains []string
    }{
        {
            name: "valid feed",
            feed: createValidFeed(),
            contains: []string{
                "<title>Test Feed</title>",
                "<description>Test Description</description>",
            },
        },
        {
            name:    "invalid feed",
            feed:    createInvalidFeed(),
            wantErr: true,
        },
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            rss, err := tt.feed.RSS()
            
            if tt.wantErr {
                assert.Error(t, err)
                return
            }
            
            assert.NoError(t, err)
            
            rssString := string(rss)
            for _, substr := range tt.contains {
                assert.Contains(t, rssString, substr)
            }
        })
    }
}
```

### Performance Testing

```go
func BenchmarkFeedGeneration(b *testing.B) {
    f := createLargeFeed(1000) // 1000 items
    
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        _, err := f.RSS()
        if err != nil {
            b.Fatal(err)
        }
    }
}

func BenchmarkCachedFeed(b *testing.B) {
    cache := NewFeedCache(time.Hour)
    f := createLargeFeed(1000)
    
    // Pre-populate cache
    rss, _ := f.RSS()
    cache.Set("test", rss)
    
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        _, found := cache.Get("test")
        if !found {
            b.Fatal("Cache miss")
        }
    }
}
```

## Next Steps

- 📚 Review the [examples](../blob/master/examples/) directory for complete implementations
- 🔧 Check [Advanced Usage](Advanced-Usage) for rich content features
- 🔌 Learn about [Framework Integration](Framework-Integration) for your web framework
