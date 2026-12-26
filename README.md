# adityamerchant.dev

The website of Aditya Merchant, built with [Hugo](https://gohugo.io). A push to `main` publishes it.

**To add an accepted change:** open [`data/changes.yaml`](data/changes.yaml) on GitHub, press the pencil, copy an entry and fill it in.

- `id` is new and never changes later. `project` is a name from [`data/projects.yaml`](data/projects.yaml); add the project there if it is new.
- `state` is `released` (then `release` is needed), `live` or `merged`.
- Set today's date in [`data/site.yaml`](data/site.yaml). All counts follow by themselves.
- A mistake stops the build, and the old site stays online. The message in the Actions tab names the entry.

The six stories are in `data/layers.yaml`, the two long ones in `content/`. The fonts are under the SIL Open Font License, see `static/fonts/`.
