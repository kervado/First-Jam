# Video ads

Use the shared [video-ad skill](https://github.com/kervado/agent-skills/blob/main/plugins/kervado-gamedev/skills/video-ad/SKILL.md) to make or revise an ad for this game. Give it a full brief, a single constraint, or just the game name. It follows the brief and fills in the creative decisions you leave open.

## Stable paths

Start with this README alone. Create `ad/` with the first actual video. One concept owns all its aspect ratios and languages.

```text
Videos/
  README.md
  ad/
    README.md
    src/
    render.sh
    portrait-en.mp4
    landscape-en.mp4
```

- Keep the first concept at `ad/`. Use `ad2/`, `ad3/` and so on for additional concepts. Keep existing numbers stable. A revision or translation stays in the same directory.
- Name finished files `<orientation>-<locale>.mp4`. Use `portrait` (9:16), `landscape` (16:9) or `square` (1:1) and a lowercase language tag such as `en` or `pt-br`. Default to both English portrait and landscape. Include only actual requested variants. Tools can enumerate these paths without reading a title.
- Describe the idea, brief, shot timing, audio, asset paths, prerequisites, render command and outputs in the concept README. Keep editable source, dependency locks and any required helper files in `src/`. Reuse game assets through repository-relative paths.
- Run `bash Videos/ad/render.sh` from the repository root. The script resolves paths from its own directory and renders the documented variants locally. Each game can use its own tools.
- Keep finished MP4s with the source. Exclude temporary frames, dependencies, draft exports and caches. Preserve existing work when revising an ad.

## Git LFS

Install Git LFS and run `git lfs install` once on each machine before adding videos. The root `.gitattributes` tracks `Videos/**/*.mp4` in LFS. Source files and documentation stay in regular Git.

After staging a video, check that `git lfs ls-files` lists it before committing. If a checkout contains text pointers, run `git lfs pull` to download the videos.

## Delivery

The shared Kervado mobile workflow ignores the root `Videos/` tree when selecting builds, store updates and playable checks. No version bump is needed for a video change. Other paths in the same push retain their usual behavior. Video generators run locally.
