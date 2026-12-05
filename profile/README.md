<p align="center">
  <img alt="Larakit, the open-source admin panel kit" src="banner.png" width="100%">
</p>

Larakit gives a Laravel app an admin panel. You describe tables, forms, actions and dashboards in your project's
language, and Larakit serves them with a polished React UI that is built in, so there is no Node and no build step.
Today it works with [Laravel Go](https://laravel.com/go) and [Laravel Rust](https://laravel.com/rust).

<p align="center">
  <a href="https://demo.larakit.com"><img alt="Try the live demo" src="demo-button.svg" height="52"></a>
  &nbsp;
  <a href="https://github.com/larakitdev/larakit/blob/main/docs/README.md"><img alt="Read the docs" src="docs-button.svg" height="52"></a>
</p>

```bash
npx larakit install
```

## A screen in a few lines

A table of posts with search and sorting, first in Go, then in Rust:

```go
larakit.For[models.Post]("posts", "Posts").Icon("file").
	Columns(
		larakit.Text("title", "Title").Sortable().Searchable(),
		larakit.Badge("status", "Status"),
		larakit.Text("created_at", "Created").Since().Sortable(),
	)
```

```rust
Resource::new("posts", "Posts", Post::query)
    .icon("file")
    .columns([
        text("title", "Title", |p: &Post| p.title.clone())
            .sortable(Post::title)
            .searchable(Post::title),
        badge("status", "Status", |p: &Post| p.status.clone()),
        text("created_at", "Created", |p: &Post| p.created_at.to_string())
            .since()
            .sortable(Post::created_at),
    ])
```

[Your first screen](https://github.com/larakitdev/larakit/blob/main/docs/getting-started/first-screen.md) adds a
form, a filter, an action and a dashboard.

## Packages

[npm](https://www.npmjs.com/package/larakit) · [crates.io](https://crates.io/crates/larakit) ·
[pkg.go.dev](https://pkg.go.dev/github.com/larakitdev/larakit-go)

Larakit is open source under the MIT license.
