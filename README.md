# Marp Templates

[![Actions Status](https://github.com/thimslugga/marp-templates/workflows/ci/badge.svg)](https://github.com/thimslugga/marp-templates)

This is a template repository for [Marp Slides](https://marp.app) with various themes. Marp is a markdown presentation ecosystem that allows you to create slides by writing simple markdown.

## Setup

Follow the setup on the [Marp CLI repository](https://github.com/marp-team/marp-cli) or use the `compose.yml`.

## Build and deploy

```shell
docker compose run generate --help

# Generate slides

# Generate html
docker compose run generate --input-dir ./slides

# PDF
docker compose run generate --input-dir ./slides --pdf

# Powerpoint
docker compose run generate --input-dir ./slides --pptx

# Launch live server and access the slides at http://localhost:8080
docker compose up
```

## Related Resources

- [Get Started](https://github.com/marp-team/marp)
- [Documentation](https://marpit.marp.app/)
- [CLI](https://github.com/marp-team/marp-cli)
