title=SnapCode
tags=tool, ide, jvm, browser
summary=Java IDE running in the browser.
~~~~~~

[Website](https://reportmill.com/SnapCode/) | [Source](https://github.com/reportmill/SnapCode)

It is free, modern, powerful, tailored for education and is the fastest and easiest way to start writing and sharing Java code. SnapCode offers modern coding features, support for Java REPL (Read-Eval-Print-Loop), support for working with projects in the cloud and full-featured library support for UI, graphics, charting, 3D and more. The full list of compelling advantages includes:

-   [Runs in any modern browser](https://reportmill.com/SnapCode/#RunsInBrowser)
-   [Runs on all major desktops (download)](https://reportmill.com/SnapCode/download.html)
-   [REPL coding - just start coding (no class/main-method boilerplate needed)](https://reportmill.com/SnapCode/#JavaRepl)
-   [REPL style output (shows stacked output as rich interactive views)](https://reportmill.com/SnapCode/#JavaRepl)
-   Support for [working in the cloud](https://github.com/reportmill/SnapCode/wiki/SnapCloud-web-projects)
-   Support for sharing running apps/code and [embedding in HTML](https://github.com/reportmill/SnapCode/wiki/Embed-SnapCode-in-HTML-page)
-   [Block Coding support](https://reportmill.com/SnapCode/#BlockCoding)
-   [Modern IDE Features](https://reportmill.com/SnapCode/#ModernFeatures)
-   [Full Featured Library Support](https://reportmill.com/SnapCode/#FullLibrary)
-   [Integrated UI Builder](https://reportmill.com/SnapCode/#UIBuilder)
-   [Java Markdown](https://reportmill.com/SnapCode/#JavaMarkdown)
-   [Integrated help system](https://reportmill.com/SnapCode/#HelpSystem)
-   Integrated developer tools

## Modern IDE Features

SnapCode has everything you expect from a modern IDE to make writing code fast and easy:

-   Syntax highlighting
-   Code completion (receiving class/type aware)
-   Matching symbol highlighting
-   Balanced character pair handling for parens/brackets
-   Inline as-you-type warnings and errors
-   Project level search (strings or symbols, references and declarations)
-   One click jump to symbol declaration, super declarations, JavaDocs and source
-   Editor shows the AST hierarchy of selected symbol

## Java REPL (Read-Eval-Print-Loop)

SnapCode allows you to avoid boilerplate code and evaluates code snippets as you type for instant feedback.

-   Implicit Class and main method declarations - just start typing code
-   Variable type 'var' for implicit variable type declaration
-   Statement terminators (semi-colons) are optional
-   Direct access to common System methods without preamble (print(), println(), etc.)
-   REPL style output (shows stacked output as rich interactive views)

Java REPL support is optional - full Java is supported, and can be auto-generated, for when code needs to be portable and compliant.

## Full Featured Library Support

SnapCode is built using the SnapKit and SnapCharts libraries giving access to advanced application features.

-   Complete UI programming with [SnapKit](https://github.com/reportmill/SnapKit)
    -   Label, Button, Slider, TextField
    -   ListView, TableView, TreeView, TabView, Browser
    -   SplitView, ScrollView, DrawerView
    -   Vector graphics shapes, arbitrary transforms, image effects, gradients, textures
    -   3D library support with OpenGL/WebGL (CameraView, VertexArray, Scene, Shape3D, Texture)
    -   UI Animation to make things sizzle, slide, jiggle and bounce
-   Complete charting support with [SnapCharts](https://github.com/reportmill/SnapCharts)
    -   Bar, Pie
    -   Scatter, Area, Line
    -   Contour, Polar Contour, Contour 3D
    -   Log Axes, Multi-Y axes
    -   Pan, Zoom, Mouse-Over labels

## Integrated UI Builder

Because the best line of code is the one you don't have to write, UI is almost always created using the with the integrated UI builder and stored in simple XML files ('.snp' files). Simply create/save a .snp file with the same name as your custom controller class, and the default controller.createUI() method will load it.

[![SnapBuilder](https://reportmill.com/snaptea/SnapBuilder/SnapBuilder.gif)](https://reportmill.com/snaptea/SnapBuilder/)

## Block Coding

Learn the basic concepts of coding in a visual way, by drag and drop. [More available here.](https://github.com/reportmill/SnapCode/wiki/Java-Block-Coding-in-SnapCode)

[![Block Coding](https://reportmill.com/SnapCode/images/BlockCoding.png)](https://reportmill.com/snaptea/SnapBuilder/)

## Java Markdown

Java Markdown (JMD) is a simple extension of [standard markdown](https://www.markdownguide.org/cheat-sheet/) that adds a new "Runnable block". Simply surround Java code in a standard markdown file with the delimiter '~~~', and code inside that block is compiled, executed and displayed. There is support for a simple **show(anything)** method that tells the viewer what to display in the block. The parameter can be anything: text, images, views, UI components, [charts](https://reportmill.com/SnapCharts), etc.

```
# Java Markdown - run live Java code in a document

~~~
show("Hello World");
~~~
```

Java Markdown files are edited in SnapCode and can be a part of a full Java project to draw from supporting classes, packages and external library depnencies. JMD can be viewed as a stand-alone browser page or inside SnapCode. This feature is still in development with many improvements to come. Click on this image to see [Java Markdown in action](https://tinyurl.com/JavaMarkdown):

[![Java Markdown](https://reportmill.com/SnapCode/images/JavaMarkdown.png)](https://tinyurl.com/JavaMarkdown)

## Interactive Help System

SnapCode also has an integrated help system to quickly find templates for almost any kind of code.