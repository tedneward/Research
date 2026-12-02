# Research
A digital garden of my notes and thoughts around all sorts of technology R-and-D

## Build
Built with [JBake](https://jbake.org/). I tried to use Gatsby, I really did. But this is just the right level of complexity (rather, simplicity) that I needed for this project. If somebody wants to take a look at what I'm doing here, and tell me what the Gatsby equivalent looks like and marvel at how wrong I steered, I totally invite a fork.

## Structure
Content is all pages, not blog posts. (I haven't removed the blog functionality entirely, but that's really not the point of the site, as will be very clear before long.) Content lives inside the content/ directory. Templates are in /templates.

Content consists of "categorypages", which are pages for the top-level categories (language, platform, storage, etc), and "pages" which have the actual notes themselves. Tags are for crossing between categories and are mostly freeform.

## TODO

* Create a Chrome Extension to "bookmark" from Chrome tabs by creating a new file in either the local filesystem or via GitHub API calls
    * Verify that the page or something like it doesn't already exist
    * Add links to an existing page

## Categories

* [AI](https://research.tedneward.com/ai/): Yeah, guess
* [Architecture](http://research.tedneward.com/architecture/): Software architecture links/research
* [Backends](http://research.tedneward.com/backends/): Software platforms
* [Clouds](http://research.tedneward.com/clouds/): Software platforms on "other peoples' servers on other peoples' dirt"
* [Distributed Systems](http://research.tedneward.com/distribution/): Distributed system research--not architecture but networking
* [Formats](http://research.tedneward.com/formats/): File and online formats (HTML, PDF, etc)
* [GameDev](http://research.tedneward.com/gamedev/): Specifically around the development of any sort of game (game frameworks, etc)
* [Hardware](http://research.tedneward.com/hardware/): Collection of links about and around hardware
* [Langdev](http://research.tedneward.com/langdev/): Language development and implementation notes/thoughts
* [Languages](http://research.tedneward.com/languages/): Any and all programming languages
* [Libraries](http://research.tedneward.com/libraries/): Collection of code; includes O-O frameworks
* [Patterns](http://research.tedneward.com/patterns/): Design patterns, architectural patterns, and so on; lots of book notes here
* [Places](http://research.tedneward.com/places/): Websites of interest "in general"
* [Platforms](http://research.tedneward.com/platforms/): Environments in which programs execute (includes native, VMs, mobile-native)
* [Presentation](http://research.tedneward.com/presentation/): Front-end layers, usually of some sort of graphical format
* [Projects](http://research.tedneward.com/projects/): Some topics I want to capture notes in but stretch across the entirety of everything, so I created a new category for my own R&D. This is a category that forkers will likely want to `rm -r *` and fill with their own pursuits.
* [Reading](http://research.tedneward.com/reading/): Specific topics of interest and reading materials related them
* [Security](http://research.tedneward.com/security/): Security-related topics
* [Storage](http://research.tedneward.com/storage/): Systems specifically designed to store data (a la "databases" but not always)
* [Teaching](http://research.tedneward.com/teaching/): Teaching-related topics
* [Thinking](http://research.tedneward.com/thinking/): Topics that are of deeper mental activity; lots of book notes here
* [Tools](http://research.tedneward.com/tools/): Bits of software that are intended to be used directly (compilers, analyzers, etc)
* [VMs](http://research.tedneward.com/vms/): Virtual machine implementations (differing from platforms mostly due to scope--platforms include libraries, open-source packages, etc)

## Tags
An open-ended list, but here's what we have so far:

* Category tags: backend, gamedev, language, distributed system, platform, reading, storage, vm, tool, place, ai
* Backends: backend, cms
* Gamedev: gamedev
* Language: language, compiled, object, metaobject, functional, logic, probabilistic programming, reactive, state machine, static, dynamic, esoteric
* Distributed Systems: distributed system, actors
* Platforms: clr, jvm, native, linux, macos, windows, browser, mobile, ios, android, llvm, nodejs, python, ruby, javascript, wasm
* VMs: interpreter, vm
* Tools: library, parsing, disassembler
* Storage: storage, static, dynamic, cms, document, keyvalue, object, relational
* Architecture/design: agent, concurrency
* Misc: research, website, security, services, ui
