# Hearth

A self-hosted home media hub: movies, shows, music, books, comics and podcasts, served to the web and to Hearth's iPhone, iPad, Mac and Apple TV apps.

This repository holds **releases only**; the source isn't published here. More at <https://hutsonlabs.com/hearth/>.

## Run it

The hub is a container image for linux/amd64 and linux/arm64:

```sh
docker pull ghcr.io/hutsonlabs/hearth:latest
```

Each [release](https://github.com/HutsonLabs/hearth/releases) names its exact image tag and has a `compose.yaml` to start from.
