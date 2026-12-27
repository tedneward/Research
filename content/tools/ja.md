title=ja
tags=tool, jvm
summary=Terminal development environment for Java.
~~~~~~

[Source](https://github.com/Netflix/ja)

`ja` is a terminal development environment for Java, bringing those capabilities to the command line through small, composable tools. The goal is to make common Java development tasks as accessible to terminal users and coding agents as they are to someone working in an IDE.

It works with module, Maven, and Gradle projects. The working directory selects the build and provides a useful focus; Java insight commands search across the applicable project contexts and can be restricted with `-p`. Insight searches inspect project code and dependencies by default. Use `--project-only` to limit matches to the selected project contexts, or `--all` to also search JDK code. These options restrict search results, not the dependencies or JDK available for resolution. When selected project contexts use distinct system images, system results use module-qualified stack-trace form to preserve their versions. Global insight searches preserve available partial results, report failed project contexts on standard error, and exit nonzero if any context encounters a query or search error. A target absent from one context does not fail a search that succeeds in another; an all-absent declaration search is a successful empty result. Each tool gets the sources, dependencies, and Java options it needs automatically. That includes standard JDK tools such as `javac`, `jdeps`, `jlink`, and `jshell`.

For module projects, the environment also supports building, testing, and distributing applications directly from `module-info.java`. A simple program can grow into one module with dependencies, then multiple modules, without introducing a separate build configuration.

## Reading

### Articles, Blogs, Essays

[Leave the ClassPath in the Rear-View Mirror](https://netflixtechblog.com/leave-the-class-path-in-the-rearview-mirror-67a85b15b6be)

