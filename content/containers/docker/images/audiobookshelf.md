title=AudioBookshelf
tags=container, reading, docker, podcast
summary=Open-source self-hosted media server for your audiobooks and podcasts.
~~~~~~

[Website](https://audiobookshelf.org/) | [Source](https://github.com/advplyr/audiobookshelf)

**Features include...**

-   Companion [android and iOS app](https://github.com/advplyr/audiobookshelf-app) w/ offline listening _(in beta)_
-   Multi-user support w/ custom permissions
-   Keeps progress per user and syncs across devices
-   Lookup and apply metadata and cover art from several providers
-   Audiobook chapter editor w/ chapter lookup
-   Audiobook tools: Embed metadata in audio files & merge multiple audio files to a single m4b
-   Search and add podcasts to download episodes w/ auto-download
-   Open RSS feeds for audiobooks and podcast episodes
-   Backups with automated backup scheduling
-   Basic ebook support and ereader (epub, pdf, cbr, cbz) + send to device (i.e. Kindle)

## Getting Started

### Docker Compose

```
services:
  audiobookshelf:
    image: ghcr.io/advplyr/audiobookshelf:latest
    # ABS runs on port 13378 by default. If you want to change
    # the port, only change the external port
    ports:
      - 13378:80
    volumes:
      # These volumes are needed to keep your library persistent
      # and allow media to be accessed by the ABS server.
      - </path/to/config>:/config
      - </path/to/metadata>:/metadata
      # The path to the left of the colon is the path on your computer,
      # and the path to the right of the colon is where the data is
      # available to ABS in Docker. You can change these lines freely
      # or add additional mounts for additional libraries.
      - </path/to/audiobooks>:/audiobooks
      - </path/to/podcasts>:/podcasts
    environment:
      - TZ=America/Toronto
      # Add other environment variables here
    restart: unless-stopped
    # Audiobookshelf does not use PUID or GUID environment variables.
    # To run as a different user, use the following directive.
    #user: 1000:1000
```

### Docker Run

```
docker pull ghcr.io/advplyr/audiobookshelf

docker run -d \
 -p 13378:80 \
 -v /path/to/config:/config \
 -v /path/to/metadata:/metadata \
 -v /path/to/audiobooks:/audiobooks \
 -v /path/to/podcasts:/podcasts \
 --name audiobookshelf \
 -e TZ="America/Toronto" \
 ghcr.io/advplyr/audiobookshelf:latest
```

