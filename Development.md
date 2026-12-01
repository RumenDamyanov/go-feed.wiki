# 🧪 Development

```bash
make quality
go test ./...
go test -race -coverprofile=coverage.out ./...
```

`make quality` runs `go vet` and `go test`. Adapter modules under `adapters/` have their own `go.mod` files. CI builds those modules separately.

See [CONTRIBUTING.md](https://github.com/RumenDamyanov/go-feed/blob/master/CONTRIBUTING.md).
