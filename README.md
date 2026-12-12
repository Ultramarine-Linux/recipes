# Ultramarine Server recipes

The app recipe catalog for Ultramarine Server. Recipes are YAML documents that
[kermo](https://github.com/Ultramarine-Linux/kermo) renders into Podman
Quadlet units. Dashboard fetches the published catalog at runtime and sends the
chosen recipe to the host inline when an app is installed.

This repository is the source of truth for recipes, their templates, and their
translations. A central origin builds it on every push to `main` and serves
the result behind Cloudflare.

## Quick start

```sh
cargo run -p recipes -- extract   # after changing any user-facing string
cargo run -p recipes -- check     # everything CI and the origin enforce
cargo run -p recipes -- build     # check, then write dist/v1/
```

Each recipe lives in `recipes/official/<id>/` or `recipes/community/<id>/`,
with its Tera templates in its own `templates/`. Image-free templates that
several recipes use (volumes, networks) are in `shared/`.

## Documentation

- [Writing recipes](docs/authoring.md): layout, tooling, what `check`
  enforces, versioning.
- [Official and community recipes](docs/tiers.md)
- [Translating recipes](docs/translations.md): extraction and Weblate.
- [Recipe catalog format](docs/catalog-format.md): the published format,
  for dashboards and anyone hosting a custom catalog.
- [Recipe origin builder](docs/origin.md): `recipes-origin`, its config,
  webhook, and image.

These pages are meant to move to the Ultramarine wiki eventually; they use
its frontmatter already.

## kermo-recipe

The checks and the bundle digest come from kermo's
[`kermo-recipe`](https://github.com/Ultramarine-Linux/kermo/tree/main/crates/kermo-recipe)
crate, a git dependency pinned by `Cargo.lock`. `cargo update -p
kermo-recipe` moves it to kermo's latest `main`. To try changes against a
local kermo checkout (this rewrites `Cargo.lock` to point at the path, so
don't commit that):

```sh
cargo --config 'patch."https://github.com/Ultramarine-Linux/kermo".kermo-recipe.path="../kermo/crates/kermo-recipe"' run -p recipes -- check
```

## License

This project is licensed under AGPL-3.0, but you may use any later version.
