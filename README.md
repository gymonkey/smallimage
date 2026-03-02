# Image Mirroring to GHCR

Automatically mirror container images from public registries to GitHub Container Registry (GHCR).

## How It Works

1. Add image references to `images.txt` (one per line)
2. Commit and push to GitHub
3. GitHub Actions automatically:
   - Checks if image exists in GHCR
   - If not, pulls from source, re-tags, and pushes to GHCR

## Image List Format

Edit `images.txt`:

```txt
# Comments start with #
docker.io/library/alpine:latest
docker.io/library/nginx:1.25-alpine
gcr.io/distroless/static:nonroot
```

## Tag Transformation

Source images are mirrored with full registry path preserved:

```
docker.io/library/alpine:latest
  → ghcr.io/<your-username>/docker.io/library/alpine:latest

gcr.io/distroless/static:nonroot
  → ghcr.io/<your-username>/gcr.io/distroless/static:nonroot
```

## Usage

1. Add images to `images.txt`
2. Commit: `git add images.txt && git commit -m "Add images"`
3. Push: `git push`
4. Check Actions tab for progress

## Pulling Mirrored Images

```bash
docker pull ghcr.io/<your-username>/docker.io/library/alpine:latest
```
