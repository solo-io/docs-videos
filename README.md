# docs-videos

Short, silent screen recordings that are shown in the Solo product documentation: click-throughs of a product UI and runs of the commands in a guide.

**Every file here is generated.** A workflow records the videos from the published steps of each guide and replaces the contents of this repository on each run. Do not edit or add files by hand, because the next run removes them.

**History is not kept.** Video files differ on every recording, so each run replaces the single commit on `main`. Do not build on this repository's commit history.

## Layout

```
<product>/index.json                 the list of videos in the folder
<product>/<version>/<video>.mp4      the recording, in the light theme
<product>/<version>/<video>-dark.mp4 the same recording in the dark theme
<product>/<version>/<video>.jpg      a still image, shown before the video plays
```

`<version>` is a release line of the product, such as `2026.12`. The folder of the current line is recorded again on every run. A folder for an older line is no longer recorded and stays as it is.
