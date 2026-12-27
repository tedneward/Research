title=Declare
tags=presentation, dsl, language
summary=A UI language for you and your AI.
~~~~~~

[Website](https://davidtemkin.github.io/declarelang/) | [Source](https://github.com/davidtemkin/declarelang) | [Language (in one file)](https://davidtemkin.github.io/declarelang/#language)

**Declare is a domain-specific language for user interfaces.** Just as SQL is a DSL for querying data, Declare is purpose-built for creating modern UIs. Its whole surface fits in your head — and inside an LLM's context window.

### ▶ [See it live — davidtemkin.github.io/declarelang](https://davidtemkin.github.io/declarelang/)

The homepage is **itself a Declare app** — the whole page you're looking at is written in the language, by an LLM. So is the calendar it links to, and the desktop, and the documentation browser.

## The whole model in one program

```
App [ width = 400, height = 140, fill = darkslategray, textColor = whitesmoke,

    count: number = 0,                               // reactive state

    onClick() { count = count + 1 },                 // click anywhere

    Text [ x = center, y = center,                   // stays centered as the window resizes
        text = { `Clicked ${count} times` }         // re-runs whenever count changes
        ]
    ]
```

Two delimiters carry the whole model: **`[ … ]`** is the view tree — views, attributes, children; **`{ … }`** is TypeScript — a value, a handler body. The `{ }` lines are _constraints_, standing relationships the runtime keeps true: click and the text updates, resize and it stays centered — you wrote no update logic for either. There is no re-render, no diffing, no dependency array, no hook.

It's reactive by construction and statically typed, with all real logic in ordinary TypeScript. One tree renders to the DOM or directly to pixels on a canvas, and, experimentally, with WebGPU from a worker or as a native Mac application — and targets beyond them, dedicated mobile runtimes among the options, are within reach given the nature of the language and runtime. And the compiler runs in the browser as readily as in a Node server, which is what removes the build step: a page can edit and re-run itself, every live example on the homepage is genuinely compiling, and the same program deploys to a static host with no Node anywhere.

