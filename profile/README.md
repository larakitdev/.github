<p align="center">
  <img alt="Larakit, the open-source admin panel kit" src="banner.png" width="100%">
</p>

Larakit adds an admin panel to a [Laravel Go](https://laravel.com/go) or [Laravel Rust](https://laravel.com/rust)
application. You describe tables, forms, actions and dashboards in your server code. Larakit sends them as Inertia
pages, and your application's own React frontend draws them with the `@larakit/react` package.

<p align="center">
  <a href="https://demo.larakit.com"><img alt="Try the live demo" src="demo-button.svg" height="52"></a>
  &nbsp;
  <a href="https://larakit.com/docs"><img alt="Read the docs" src="docs-button.svg" height="52"></a>
</p>

```bash
npx larakit install
```

## A screen in a few lines

A table of posts with search and sorting, first in Go, then in Rust:

```go
larakit.For[models.Post]("posts", "Posts").Icon("file").
	Columns(
		larakit.TextColumn("title").Sortable().Searchable(),
		larakit.TextColumn("status").Badge(),
		larakit.TextColumn("created_at").Label("Created").Since().Sortable(),
	)
```

```rust
Resource::new("posts", "Posts", Post::query)
    .icon("file")
    .columns([
        TextColumn::make(Post::title).sortable().searchable(),
        TextColumn::make(Post::status).badge(),
        TextColumn::make(Post::created_at)
            .label("Created")
            .since()
            .sortable(),
    ])
```

"Your first resource" in the [docs](https://larakit.com/docs) builds it step by step and adds a form, a filter and a
button.

## Packages

[npm](https://www.npmjs.com/package/larakit) · [crates.io](https://crates.io/crates/larakit) ·
[pkg.go.dev](https://pkg.go.dev/github.com/larakitdev/larakit-go)

Larakit is open source under the MIT license.
