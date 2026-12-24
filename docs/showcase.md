# Showcase

Every image is real program output, generated offline with no network and no keys. Test data is invented and keeps the real upstream layout.

```sh
docs/showcase/make-screenshots.sh           # both stages
docs/showcase/make-screenshots.sh --text    # run the commands (needs cargo)
docs/showcase/make-screenshots.sh --render  # SVG and PNG (needs rsvg-convert, from librsvg)
```

## Toxic releases and Superfund sites from invented responses

```sh
cargo run -q --example envirofacts_showcase
```

![Toxic releases and Superfund sites from invented responses](showcase/envirofacts_showcase.png)

## An air-quality reading from an invented response

```sh
cargo run -q --example aqs_showcase
```

![An air-quality reading from an invented response](showcase/aqs_showcase.png)
