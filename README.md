# Kashmira Signage

Digital signage for store TVs: an Android TV launcher and a web admin panel.

> Source code is private (client work). This repository shows what the project does.

![Admin panel: media library](screenshots/media.webp)
*Admin panel: media library*

![Admin panel: stores](screenshots/stores.png)
*Admin panel: stores*

## How it was built
Spec-driven development with AI: I wrote down what the system must do (features, stack, order of work), then built against that spec in 2 prompts within one 5-hour Claude (Sonnet) usage limit. I don't know Kotlin. Deployment was done manually by me on Google Cloud VMs.

## What it does
- A new TV shows a 6-digit code; I claim it in the panel and it connects
- Each store can have its own playlist
- Content is saved on the TV, so ads keep playing when the internet drops
- Campaigns scheduled by date, time of day and weekday
- Panel shows which screens are online and what is playing
- Remote screenshot of any TV
- Reports on how many times each ad played

## Honest note
Urgent job, working in about an hour. The UI is unfinished and it is not a finished product.

## Stack
Kotlin, ExoPlayer, .NET 8, MySQL, React, Google Cloud

## Architecture

```mermaid
flowchart LR
  TV[Android TV launcher: Kotlin + ExoPlayer] -->|6-digit code, claim| API[.NET 8 API]
  ADM[React admin panel] --> API
  API --> DB[(MySQL)]
  subgraph GCP[Google Cloud VMs]
    API
    DB
  end
  TV -.-> CACHE[Content saved on the TV: plays offline]
```

## Project structure (high level)

```text
Kashmira Signage
|-- Android TV app    Kotlin + ExoPlayer: pairing code, playlists, offline cache, screenshots
|-- Admin panel       React: screens, stores, media, playlists, reports
|-- API               .NET 8
`-- Database          MySQL
```
