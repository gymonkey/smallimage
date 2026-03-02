# Image Mirroring to GHCR Design

**Date**: 2026-03-02
**Status**: Approved

## Overview

A GitHub Actions-based image mirroring system that automatically syncs container images from public registries to GitHub Container Registry (GHCR) when an image list is updated.

## Requirements

1. Maintain a list of container images in a plain text file
2. When the list is updated and pushed to GitHub, trigger GitHub Actions
3. Pull images and push them to GHCR with preserved tags
4. Mirror path should include the full original registry path
5. Skip images that already exist in GHCR
6. Public source images only
7. Fail-fast error handling

## Project Structure

```
smallimage/
├── images.txt           # Image list file (one image reference per line)
├── .github/
│   └── workflows/
│       └── sync.yml     # GitHub Actions workflow
└── README.md            # Usage documentation
```

## images.txt Format

**Format**: Plain text, one image reference per line

**Example**:
```txt
# Comment lines start with # and are ignored
docker.io/library/alpine:latest
docker.io/library/nginx:1.25-alpine
gcr.io/distroless/static:nonroot
```

**Rules**:
- Empty lines and comments (lines starting with `#`) are ignored
- Each line contains a complete image reference (registry, repository, tag)
- Supports any public container registry

## Workflow Design

**Trigger**: When `images.txt` changes on the `main` branch

**Core Logic**:
```
1. Read images.txt, parse image references line by line
2. For each image:
   a. Generate new tag: ghcr.io/<username>/<full source path>:<original tag>
   b. Check if image already exists in GHCR
   c. If exists → skip
   d. If not exists:
      - docker pull <source image>
      - docker tag <source image> <new image>
      - docker push <new image>
```

**Tag Transformation Examples**:
```
Source: docker.io/library/alpine:latest
Target:  ghcr.io/gymonkey/docker.io/library/alpine:latest

Source: gcr.io/distroless/static:nonroot
Target:  ghcr.io/gymonkey/gcr.io/distroless/static:nonroot
```

**Image Existence Check**: Use `docker manifest inspect ghcr.io/...` - success means exists, failure means not exists.

## Error Handling

**Fail-Fast Strategy**:
- Pull failure → Immediately terminate workflow, report error
- Push failure → Immediately terminate workflow, report error
- Tag format error → Immediately terminate workflow, report error

**Error Reporting**:
- Use GitHub Actions `set-output` and `if: failure()` mechanisms
- Clearly display failed image and reason on workflow run page

## GitHub Actions Configuration

**Workflow Structure**:
```yaml
name: Sync Images to GHCR

on:
  push:
    paths:
      - 'images.txt'
    branches:
      - main

permissions:
  contents: read
  packages: write

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - Checkout code
      - Login to GHCR
      - Read images.txt
      - Loop through each image:
        - Check if exists in GHCR
        - If not, pull, tag, and push
```

**Key Configuration**:
- `packages: write` permission for pushing to GHCR
- Use `GITHUB_TOKEN` for automatic authentication
- Shell script to handle loop logic

## Implementation Approach

**Selected**: Plan A - Pure GitHub Actions with Docker CLI

**Rationale**:
- Simplest and most direct approach with no additional dependencies
- GitHub Actions has built-in Docker CLI support
- GHCR authentication works out of the box with `GITHUB_TOKEN`
- Sufficient for current requirements without over-engineering
