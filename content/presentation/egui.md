title=egui
tags=presentation, linux, macos, windows, browser, rust
summary=An easy-to-use immediate mode GUI in Rust that runs on both web and native
~~~~~~

[Website](https://www.egui.rs/) | [Source](https://github.com/emilk/egui)

`egui` is an [immediate mode GUI library](https://en.wikipedia.org/wiki/Immediate_mode_GUI), as opposed to a _retained mode_ GUI library. The difference between retained mode and immediate mode is best illustrated with the example of a button: In a retained GUI you create a button, add it to some UI and install some on-click handler (callback). The button is retained in the UI, and to change the text on it you need to store some sort of reference to it. By contrast, in immediate mode you show the button and interact with it immediately, and you do so every frame (e.g. 60 times per second). This means there is no need for any on-click handler, nor to store any reference to it. In `egui` this looks like this: `if ui.button("Save file").clicked() { save(file); }`.

