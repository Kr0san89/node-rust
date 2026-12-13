# Docker Node & Rust Image

[![dockeri.co](https://dockerico.blankenship.io/image/krosan89/node-rust)](https://hub.docker.com/r/krosan89/node-rust)

[![GitHub issues](https://img.shields.io/github/issues/Kr0san89/node-rust.svg "GitHub issues")](https://github.com/Kr0san89/node-rust)
[![GitHub stars](https://img.shields.io/github/stars/Kr0san89/node-rust.svg "GitHub stars")](https://github.com/Kr0san89/node-rust)

Having the current stable node docker images with the newest rust see https://github.com/nodejs/docker-node

Package will be built at least once a month with a Github Action to ensure latest security fixes from NodeJS and new Rust versions are provided

Dockerhub Image: https://hub.docker.com/r/krosan89/node-rust

## Available Tags

| Node | Tags |
| ---- | ---- |
| 26 | `26`, `26-bookworm`, `26-trixie` |
| 24 | `24`, `24-bookworm`, `24-trixie` |
| 22 | `22`, `22-bookworm`, `22-bullseye` |

## Build Image Manually

Each version lives in its own folder (e.g. `26/`, `24-trixie/`). Build from that folder:

```
docker build --progress plain -t krosan89/node-rust:26 26/
docker push krosan89/node-rust:26
```

Variants work the same way, e.g. `24-trixie`:

```
docker build --progress plain -t krosan89/node-rust:24-trixie 24-trixie/
docker push krosan89/node-rust:24-trixie
```
