# go-feed Wiki

Welcome to the **go-feed** documentation! This wiki provides comprehensive guides and examples for using go-feed to generate RSS and Atom feeds in your Go applications.

## 🚀 Getting Started

### New to go-feed?
Start here to get up and running quickly:

- 📖 **[Quick Start Guide](Quick-Start)** - Install and create your first feed in minutes
- 🔧 **[Basic Usage](Basic-Usage)** - Learn core concepts and essential functionality

### Core Library Features

go-feed is a framework-agnostic Go module that provides:
- **Zero Dependencies** - Core library has no external dependencies
- **Multiple Formats** - Generate both RSS 2.0 and Atom 1.0 feeds
- **Rich Content** - Support for images, enclosures, categories, and metadata
- **Type Safety** - Modern Go with comprehensive type definitions
- **High Performance** - Optimized for production workloads

## 🔌 Framework Integration

### Available Adapters

go-feed provides dedicated adapters for popular Go web frameworks:

| Framework | Adapter Module | Description |
|-----------|---------------|-------------|
| **[Gin](https://gin-gonic.com/)** | `adapters/gin` | Lightweight HTTP web framework |
| **[Echo](https://echo.labstack.com/)** | `adapters/echo` | High performance, minimalist framework |
| **[Fiber](https://gofiber.io/)** | `adapters/fiber` | Express-inspired web framework |
| **[Chi](https://go-chi.io/)** | `adapters/chi` | Lightweight, idiomatic router |
| **Standard net/http** | Core library | Built-in Go HTTP package |

### Learn More
- 🔌 **[Framework Integration](Framework-Integration)** - Complete guide to using adapters
- 📚 **[Adapter Architecture](../blob/master/adapters/README.md)** - Understanding the module separation

## 📚 Advanced Guides

### Deep Dive Documentation

- 🚀 **[Advanced Usage](Advanced-Usage)** - Rich content features, enclosures, and complex scenarios
- 🎯 **[Best Practices](Best-Practices)** - Production tips, performance optimization, and caching strategies
- 📋 **[API Reference](API-Reference)** - Complete method and type reference

### Advanced Topics Covered

#### Advanced Usage
- **Rich Content Features** - Images, enclosures, categories
- **Custom Elements** - Extending feeds with custom data
- **Database Integration** - Generating feeds from databases
- **API Integration** - Dynamic feed generation from external APIs
- **Testing** - Unit testing strategies for feeds

#### Best Practices
- **Performance Optimization** - Caching strategies and memory management
- **Security Considerations** - Safe content handling and validation
- **Production Deployment** - Monitoring, logging, and error handling
- **SEO & Standards** - Feed optimization and compliance

## 🏗️ Architecture Overview

### Clean Module Design

```
go-feed/
├── 📦 Core Library (zero dependencies)
│   ├── feed.go          # Main feed structure
│   ├── rss.go           # RSS 2.0 generation
│   ├── atom.go          # Atom 1.0 generation
│   └── errors.go        # Error definitions
│
└── 🔌 Framework Adapters (separate modules)
    ├── adapters/gin/    # Gin framework adapter
    ├── adapters/echo/   # Echo framework adapter
    ├── adapters/fiber/  # Fiber framework adapter
    └── adapters/chi/    # Chi router adapter
```

### Installation Philosophy

- **Modular Installation** - Install only what you need
- **Zero Core Dependencies** - Core library stays lightweight
- **Framework Isolation** - Each adapter is independently versioned
- **Clean Separation** - Framework concerns don't leak into core

## 📋 Quick Reference

### Basic Feed Creation

```go
// 1. Create a new feed
f := feed.New()

// 2. Set metadata
f.SetTitle("My Blog")
f.SetDescription("Latest posts")
f.SetLink("https://example.com")

// 3. Add items
f.AddItem(feed.Item{
    Title:   "Hello World",
    Link:    "https://example.com/hello",
    PubDate: time.Now(),
})

// 4. Generate output
rss, _ := f.RSS()    // RSS 2.0
atom, _ := f.Atom()  // Atom 1.0
```

### Framework Integration Examples

```go
// Gin
r.GET("/feed.xml", ginadapter.Feed(createFeed))

// Echo  
e.GET("/feed.xml", echoadapter.Feed(createFeed))

// Fiber
app.Get("/feed.xml", fiberadapter.Feed(createFeed))

// Chi
r.Get("/feed.xml", chiadapter.Feed(createFeed))
```

## 🔗 External Resources

### Official Documentation
- 📖 **[README](../blob/master/README.md)** - Project overview and quick examples
- 🤝 **[Contributing](../blob/master/CONTRIBUTING.md)** - How to contribute to the project
- 🔒 **[Security](../blob/master/SECURITY.md)** - Security policy and vulnerability reporting

### Standards & Specifications
- 📄 **[RSS 2.0 Specification](https://www.rssboard.org/rss-specification)**
- 📄 **[Atom 1.0 Specification](https://tools.ietf.org/html/rfc4287)**
- 📄 **[Media RSS Specification](https://www.rssboard.org/media-rss)**

## 🆘 Need Help?

### Support Channels
- 🐛 **[GitHub Issues](https://github.com/rumendamyanov/go-feed/issues)** - Bug reports and feature requests
- 💬 **[GitHub Discussions](https://github.com/rumendamyanov/go-feed/discussions)** - Questions and community support
- 📧 **Email** - Contact maintainers for private inquiries

### Contributing
- 🔄 **[Pull Requests](https://github.com/rumendamyanov/go-feed/pulls)** - Code contributions welcome
- 📝 **Documentation** - Help improve these docs
- 🧪 **Testing** - Add test cases and examples

---

## Navigation

| Section | Purpose | Best For |
|---------|---------|----------|
| **[Quick Start](Quick-Start)** | Get started fast | New users, rapid prototyping |
| **[Basic Usage](Basic-Usage)** | Learn fundamentals | Understanding core concepts |
| **[Framework Integration](Framework-Integration)** | Web framework setup | Production applications |
| **[Advanced Usage](Advanced-Usage)** | Rich features | Complex requirements |
| **[Best Practices](Best-Practices)** | Production tips | Scaling and optimization |
| **[API Reference](API-Reference)** | Complete reference | Development and debugging |

**Happy feed generation! 🚀**

