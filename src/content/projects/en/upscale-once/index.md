---
title: 'upscale-once: turn photos into HD on your Mac and leave nothing behind'
summary: 'A bash script that downloads an AI model, doubles the resolution of a folder of photos and deletes everything it downloaded.'
date: '2026-12-28'
draft: false
tags:
  - Bash
  - AI
  - CLI
  - MacOS
repoUrl: 'https://github.com/PatricioPoncini/upscale-once'
---

## What is upscale-once?

upscale-once is a bash script for Macs with Apple Silicon. You give it a folder of photos, it doubles the width and height of each one with the SeedVR2 3B model and, after a successful run, it deletes the model.

## Why did I build it?

I wanted to turn old photos into HD without uploading them to an online service, and I was curious to try a local AI model. But I only use it once in a while, and I did not want to keep 7 GB on my disk.

## How does it work?

![The upscale-once flow](/photos/upscale-once-flow-en.svg)

- **Local:** the photos never leave your Mac.
- **Clean:** the model and packages are downloaded to a folder inside the project, which is deleted at the end.
- **Resumable:** if it is interrupted, the next run continues with the remaining photos.
- **Safe:** the originals are never modified, and if something fails the model is kept.

## How to use it

```sh
brew install uv
git clone https://github.com/PatricioPoncini/upscale-once.git
cd upscale-once
./upscale.sh ~/Desktop/photos
```

The results are saved in `~/Desktop/photos_hd`. It needs about 10 GB of free space while it runs, and by default it skips photos over 2.25 MP.

Add `--compare` to open a page that compares the before and after, or `--try` to test a single photo before continuing with the rest.

## Technologies used

- **Bash**, compatible with the 3.2 version that ships with macOS
- **[mflux](https://github.com/filipstrand/mflux)**, to run the model on MLX
- **[uv](https://docs.astral.sh/uv/)**, to run mflux without installing it permanently

I wrote about the problems I found along the way in [this post](/en/blog/upscaling-local-descartable).
