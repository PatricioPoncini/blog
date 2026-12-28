---
title: 'Can AI improve a blurry photo? Yes, and without uploading it anywhere'
summary: 'Turning old, small or blurry photos into HD no longer requires an online service. How to do it on your own Mac with SeedVR2 and a bash script that downloads the model, upscales the whole folder and deletes the 7 GB when it is done. With the before and after of three photos.'
date: '2026-12-28'
draft: false
tags:
  - AI
  - Bash
  - MacOS
  - CLI
  - DeveloperTools
---

## Contents

- [The problem](#the-problem)
- [What upscale-once does](#what-upscale-once-does)
- [The result](#the-result)
- [Comparing before and after](#comparing-before-and-after)
- [Everything in one folder](#everything-in-one-folder)
- [What was not so simple](#what-was-not-so-simple)
- [When not to delete](#when-not-to-delete)
- [Limits](#limits)
- [Conclusion](#conclusion)

## The problem

I had some small, old photos that I wanted in HD. There are plenty of online services for that: you upload the photo, wait and download the result. But these are personal photos, and I preferred to keep them on my machine.

The alternative is to run the model locally, which I also wanted to try. The catch is space: the model I chose weighs about 7 GB, and this is something I do once in a while. I did not want to keep all of that installed for occasional use.

That is how [upscale-once](https://github.com/PatricioPoncini/upscale-once) came about: a bash script that downloads the model, upscales a folder of photos and then deletes everything it downloaded.

## What upscale-once does

It takes three lines to install and one to use:

```sh
brew install uv
git clone https://github.com/PatricioPoncini/upscale-once.git
cd upscale-once
./upscale.sh ~/Desktop/photos
```

The results are saved as PNG files in `~/Desktop/photos_hd`, at practically twice the width and height (mflux rounds down slightly). The originals are never touched.

![The upscale-once flow: download, process, check and only then delete](/photos/upscale-once-flow-en.svg)

There are two pieces under the hood:

- **SeedVR2 3B**, a diffusion model that increases image resolution. It does not stretch pixels: it generates new detail based on what it sees.
- **[mflux](https://github.com/filipstrand/mflux)**, a project that runs image models on MLX, Apple's framework for its own chips. It does the heavy lifting.

## The result

I tried it with three small public domain photos. In each comparison, the photo is at the top and the detail from the yellow box is at the bottom. The "before" is enlarged to the same size so you can compare them.

**A parrot, from 400x300 to 788x592.** The edge of the beak and the eye become well defined, and the JPG compression blocks disappear.

![Before and after of a parrot photo, with a detail of the head](/photos/upscale-once-parrot-en.jpg)

**A building in Budapest, from 480x555 to 960x1110.** The photo was taken with a phone in 2007. The window frames and moldings look much sharper.

![Before and after of a building photo, with a detail of the window](/photos/upscale-once-building-en.jpg)

**A locomotive, from 314x345 to 624x684.** It is the smallest of the three and the one where the change is most noticeable: the headlights, the buffers and the parts at the front go from smudges to well-defined shapes.

![Before and after of a locomotive photo, with a detail of the front](/photos/upscale-once-train-en.jpg)

One thing to keep in mind: because the model generates what is missing, very small text can change, like the number on this locomotive. For family photos, landscapes or memories that is not a problem, and the originals are always left intact.

## Comparing before and after

You do not need to open the files one by one to see if it was worth it. With `--compare`, a page opens at the end with a slider over each photo:

```sh
./upscale.sh ~/Desktop/photos --compare
```

![The comparison page with the building photo: the original on the left, the result on the right](/photos/upscale-once-compare.jpg)

It also has zoom, which is where the difference shows the most. It is a local HTML file that reads the photos from your disk, so nothing is uploaded here either. And if the folder was already upscaled, it only creates the page, without downloading the model.

For a large folder, it is worth starting with `--try`: it upscales a single photo, shows you the comparison and asks whether to continue with the rest.

## Everything in one folder

To delete everything, you first need to know where everything is. By default, each tool stores its files in a different place: Hugging Face, mflux and `uv` all have their own cache.

Finding the model in the global cache and deleting it was a bad idea, because another project could be using those same files. It is simpler to make sure they never get there:

```sh
CACHE="$REPO/.cache"
export HF_HOME="$CACHE/huggingface"
export HF_HUB_CACHE="$HF_HOME/hub"
export MFLUX_CACHE_DIR="$CACHE/mflux"
export UV_CACHE_DIR="$CACHE/uv"
export UV_PYTHON_INSTALL_DIR="$CACHE/python"
```

With those variables, the model, the Python packages and even Python itself, if `uv` needs to download it, end up inside the project. Cleaning up becomes an `rm -rf` of a single folder that the script created.

To run mflux I use `uvx`, which runs a Python tool without installing it permanently. The version is pinned to `mflux==0.25.0`, and that matters because of what comes next.

## What was not so simple

In my head, the first version of the script was three lines: download, process, delete. The problems showed up when I tested it with real folders and read the mflux code.

### Exit code 0 does not mean it finished

The natural thing is to trust the exit code: if mflux returns 0, it worked and I can delete the model. But mflux stops when a MacBook's battery drops to 5%. It prints a message, stops processing and **exits with 0**.

That is reasonable from its point of view: it was a controlled stop, not an error. For my script it would be a silent disaster: 40 photos pending, 12 processed, the model deleted and a "done" on the screen.

So the exit code is only one of the signals. After running mflux, the script goes through the list of pending photos and checks that each one has its result.

### A file that exists may not be complete

The next obvious step is to check whether `photo.png` exists. That is not enough either: if the process is cut off while saving, it leaves a half-written file. It exists, it has the right name and it is broken.

Luckily, the PNG format has a recognizable ending. Every complete PNG ends with a chunk called `IEND`, which is always the same bytes:

```sh
is_complete() {
  [ -f "$1" ] && [ "$(tail -c 8 "$1" | xxd -p)" = "49454e44ae426082" ]
}
```

Reading 8 bytes per photo is practically free, and it catches truncated files. It does not validate the whole image, but it does answer the question I care about: did it finish saving?

The same function solves another problem. If you stop the process with `Ctrl+C`, the next run skips the complete photos and continues with the rest. There is no state file and no database: **the results themselves are the state**. It is the same [idempotency](/en/blog/que-es-la-idempotencia) idea we use in an API, applied to a folder.

### The mystery of `photo_photo.png`

mflux accepts several images in the same command, which is worth using so the model is loaded only once. It also lets you use `{image_name}` in the output path. But when I combined the two, the files came out as `photo_photo.png`.

The reason is in its code: when it receives more than one path, it adds `_{image_name}` to the output name on its own. If you had already included it, it appears twice.

However, if it receives **a single path** and that path is a folder, it processes everything inside without adding anything. So the script builds a temporary folder with symbolic links to the pending photos and passes that folder. This also makes it possible to leave out the ones that are already done and to convert iPhone HEIC files, a format mflux does not pick up, without writing anything to the original folder.

### Folders with braces in their name

mflux runs the output path through Python's `.format()`, which interprets anything between braces. A folder called `trip {2019}` breaks the command, and only once the first photo has been processed and it is time to save it.

The fix is to double the braces, which is how you escape them:

```sh
template="$(printf '%s' "$OUTPUT" | sed 's/[{}]/&&/g')/{image_name}.png"
```

### Two photos, one result

If the folder has a `beach.jpg` and a `beach.png`, both would produce `beach.png`. In that case the script does not start and asks you to rename one of them. It could make up a name, but I prefer a clear error at the beginning over a surprise at the end.

## When not to delete

All those checks exist to make a single decision: delete or not. This is the rule I ended up with:

| What happened                         | Is the model deleted? |
| ------------------------------------- | --------------------- |
| Every pending photo was completed     | Yes                   |
| You tried `--try` and chose to stop   | Yes                   |
| mflux failed or results are missing   | No                    |
| You stopped the process with `Ctrl+C` | No                    |
| A photo may have come out black       | No, and it warns you  |
| You used `--keep-model`               | No                    |

The two possible mistakes do not cost the same. If I keep the model when I should not, you lose 7 GB of disk until you run `./upscale.sh clean`. If I delete it when I should not, you have to download it again. And if I also say it finished when it did not, you may find out months later. When in doubt, the script does not delete, and it tells you.

## Limits

- **It only works on Macs with Apple Silicon**, because it depends on MLX.
- **It skips photos over 2.25 MP by default.** Doubling the width and height multiplies the pixels by four, and the output limit is 9 MP. That leaves out the 12 MP photos from a current phone: it is meant for small photos.
- **Memory is the constraint.** A photo with a 9 MP output peaked at 11.4 GB on my 16 GB Mac. You can raise the limit with `MAX_MP=20`, but I have not tested it above 9.
- **Every use downloads everything again.** That is the price of leaving nothing behind. If you are going to process several folders, use `--keep-model` and run `clean` at the end.

If you use it every week, install mflux and keep the model on disk. This script is for the other case.

## Conclusion

The part that seemed hard, running an AI model on my machine, took one command. mflux does that job very well. What took time was everything around it:

- **Isolate** what you download, so you can delete it without affecting anything else.
- **Check the result**, not the exit code.
- **Be able to resume**, using the finished files as the state.
- **When in doubt, keep it.** Deleting is the last step, and it has to be earned.

None of this is specific to AI. It applies to any script that ends in an `rm -rf`.

The code is on [GitHub](https://github.com/PatricioPoncini/upscale-once): a bash script and an HTML page.

**Thanks for reading, see you in the next one!** 👋
