title=Topcoat
tags=presentation, browser, distribution
summary=A batteries-included framework for building web apps.
~~~~~~

[Source](https://github.com/tokio-rs/topcoat)

Topcoat is a modular, batteries-included Rust framework for building full-stack apps. It prioritizes simplicity and productivity. See [Learn Topcoat](https://github.com/tokio-rs/topcoat#learn-topcoat) to get started, or the [Roadmap](https://github.com/tokio-rs/topcoat#roadmap) for what's coming next.

**Early-stage and experimental. Expect breaking changes.**

```
use topcoat::{
    Result,
    context::Cx,
    router::{module_router, page},
    view::{View, component, view},
};

#[tokio::main]
async fn main() {
    topcoat::start(module_router!().build()).await.unwrap();
}

#[page]
async fn home(cx: &Cx) -> Result<impl View> {
    Ok(view! {
        <!DOCTYPE html>
        <html>
            <body>
                hello(name: "World")
            </body>
        </html>
    })
}

#[component]
async fn hello(cx: &Cx, name: &str) -> Result<impl View> {
    Ok(view! { <h1>"Hello, " (name) "!"</h1> })
}
```