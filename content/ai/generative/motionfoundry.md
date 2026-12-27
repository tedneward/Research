title=Motion Foundry
tags=ai, video, video generation, animation generation
summary=Local, agent-first motion production with Studio, CLI, HTTP API and MCP; deterministic SVG, Sharp and FFmpeg rendering.
~~~~~~

[Source](https://github.com/radicalgeek/motion-foundry)

Motion Foundry creates animated graphics and assembles videos on your own computer. Describe the scenes, text, diagrams, timing and media in a JSON project, then preview and render it through a browser editor, command-line tool or API.

It is designed for repeatable production: reuse a layout, change the content, apply a custom brand and produce another video. AI agents and scripts can use the same project format and tools as the human editor.

The renderer runs locally using SVG, Sharp and FFmpeg. It can combine its graphics with video, images, narration, music and captions that you supply. Footage from cameras, screen recordings or external generation tools can be brought into a composition.

## What can I use it for?

[](https://github.com/radicalgeek/motion-foundry#what-can-i-use-it-for)

| Use | Examples |
| --- | --- |
| Animated explanations | Process diagrams, timelines, comparisons and system diagrams |
| Slide deck inserts | Export a scene as a video and PNG poster for an editable deck |
| Video graphics | Opening titles, chapter cards, captions and closing scenes |
| Social videos | Landscape, portrait, vertical and square versions of a sequence |
| Video composition | Combine footage, a presenter, narration, music and graphics on a timed sequence |
| Overlays and background replacement | Transparent graphics, green-screen footage and supplied subject mattes |
| Automated production | Generate variations from a script, review sample frames and queue renders through an API |

Outputs include MP4 videos, transparent WebM overlays, PNG stills, JPEG contact sheets and SRT caption files. Video renders also produce a JSON manifest identifying the project, brand, timing and source assets.

The public distribution includes a **Neutral** visual style and generic examples. You can add private brand packs without changing the renderer.

## Install and start

Requirements:

-   **Node.js 22.12 or later** and npm.
-   **FFmpeg 7 or later**, with `ffmpeg` and `ffprobe` available on your command path.

Check the tools before installing:

    node --version
    npm --version
    ffmpeg -version
    ffprobe -version

Clone the repository, install its dependencies and build all applications:

    git clone https://github.com/radicalgeek/motion-foundry.git
    cd motion-foundry
    npm ci
    npm run build
    npm run seed
    npm run start --workspace @motion-foundry/api

Leave that terminal running and open **[http://localhost:4310](http://localhost:4310/)**. The service hosts both the Studio and the API.

`npm run seed` creates eight sample projects and variants in local storage. It also generates demonstration audio with FFmpeg. On macOS it uses the built-in `say` command for sample narration; on other systems that narration track is silent, with the written captions still available. These are demonstration assets.

## Make your first video

### In the browser

1.  Open the Studio and choose **Getting started** from the project list. It contains a title, an animated process and a closing scene.
2.  Select a scene and change its title, body text, items or duration in **Properties**. Use **Add** to insert another scene template.
3.  Click **Save** to update the stored project and its preview.
4.  Open **QA** and resolve any errors before rendering.
5.  Click **Render**, then open the **Renders** tab. When the job is complete, use **Open video** to view the result.

To start from scratch, click **+** beside **Projects**, enter a title and choose **Neutral** and an output preset. The **Source** tab lets you edit the complete JSON project; click **Apply source**, then **Save**.

### From the command line

With the API still running, open a second terminal in the repository directory. Render the supplied example:

    npm run motion -- validate getting-started
    npm run motion -- still getting-started --time 6
    npm run motion -- contact-sheet getting-started
    npm run motion -- render getting-started --key getting-started-v1 --wait


Inspect the still and contact sheet before rendering. The commands return JSON containing their output paths. A successful video job has `"status": "complete"` and an `output` path to the finished file.

Create a simple six-second title video of your own:

    npm run motion -- create "Hello motion" --brand neutral --preset course-hd --template foundation.title
    npm run motion -- validate hello-motion
    npm run motion -- still hello-motion --time 2
    npm run motion -- render hello-motion --key hello-motion-v1 --wait

The project ID is returned by `create`; for this title it is `hello-motion`. Open the Studio to edit it further. Use a new render key after changing a project; repeating the same key retrieves the existing job.

The `course-hd` preset is ordinary **1920 × 1080** landscape video. Discover other formats, brands and templates with:

    npm run motion -- brands
    npm run motion -- templates --ratio social-square
    npm run motion -- components

