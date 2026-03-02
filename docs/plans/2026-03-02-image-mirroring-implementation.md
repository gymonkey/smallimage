# Image Mirroring to GHCR Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a GitHub Actions-based image mirroring system that syncs container images from public registries to GHCR when an image list is updated.

**Architecture:** Pure GitHub Actions with Docker CLI - read images from a text file, check if each image exists in GHCR, and if not, pull from source, re-tag with GHCR prefix, and push to GHCR.

**Tech Stack:** GitHub Actions, Docker CLI, Bash shell scripting

---

### Task 1: Create images.txt template file

**Files:**
- Create: `images.txt`

**Step 1: Create the images.txt file with example content**

```txt
# Container Images to Mirror to GHCR
# Add one image reference per line
# Lines starting with # are comments

# Example images
docker.io/library/alpine:latest
docker.io/library/nginx:1.25-alpine
# gcr.io/distroless/static:nonroot
```

**Step 2: Commit**

```bash
git add images.txt
git commit -m "feat: add images.txt template with examples"
```

---

### Task 2: Create GitHub Actions workflow file

**Files:**
- Create: `.github/workflows/sync.yml`

**Step 1: Create the workflow file structure**

```yaml
name: Sync Images to GHCR

on:
  push:
    paths:
      - 'images.txt'
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read
  packages: write

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Read images and sync
        run: |
          # Script will be added in next task
          echo "Sync script placeholder"
```

**Step 2: Commit**

```bash
git add .github/workflows/sync.yml
git commit -m "feat: add GitHub Actions workflow structure"
```

---

### Task 3: Implement image sync script

**Files:**
- Modify: `.github/workflows/sync.yml`

**Step 1: Replace the placeholder with full sync script**

```yaml
      - name: Read images and sync
        run: |
          # Get GitHub username for GHCR prefix
          USERNAME="${{ github.actor }}"

          # Read images.txt, skip comments and empty lines
          while IFS= read -r line || [[ -n "$line" ]]; do
            # Skip empty lines
            [[ -z "$line" ]] && continue

            # Skip comments
            [[ "$line" =~ ^[[:space:]]*# ]] && continue

            # Trim whitespace
            IMAGE=$(echo "$line" | xargs)

            echo "Processing: $IMAGE"

            # Generate GHCR target image name
            # Replace / with _ for registry path, then reconstruct
            TARGET="ghcr.io/${USERNAME}/${IMAGE}"

            echo "Target: $TARGET"

            # Check if image already exists in GHCR
            if docker manifest inspect "$TARGET" &>/dev/null; then
              echo "✓ Image already exists in GHCR, skipping"
              continue
            fi

            echo "→ Pulling source image..."
            if ! docker pull "$IMAGE"; then
              echo "✗ Failed to pull: $IMAGE"
              exit 1
            fi

            echo "→ Tagging image..."
            if ! docker tag "$IMAGE" "$TARGET"; then
              echo "✗ Failed to tag: $TARGET"
              exit 1
            fi

            echo "→ Pushing to GHCR..."
            if ! docker push "$TARGET"; then
              echo "✗ Failed to push: $TARGET"
              exit 1
            fi

            echo "✓ Successfully synced: $IMAGE → $TARGET"
            echo "---"

          done < images.txt
```

**Step 2: Commit**

```bash
git add .github/workflows/sync.yml
git commit -m "feat: implement image sync script with existence check"
```

---

### Task 4: Create README documentation

**Files:**
- Create: `README.md`

**Step 1: Create comprehensive README**

```markdown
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
```

**Step 2: Commit**

```bash
git add README.md
git commit -m "docs: add comprehensive README"
```

---

### Task 5: Add .gitignore for common patterns

**Files:**
- Create: `.gitignore`

**Step 1: Create .gitignore**

```gitignore
# OS
.DS_Store
Thumbs.db

# Editor
.vscode/
.idea/
*.swp
*.swo
*~
```

**Step 2: Commit**

```bash
git add .gitignore
git commit -m "chore: add .gitignore"
```

---

## Verification Steps

After implementation, verify the setup:

**1. Check workflow file syntax**

Visit: `.github/workflows/sync.yml` in GitHub repo - should show no syntax errors

**2. Test trigger by modifying images.txt**

```bash
# Add a test image
echo "docker.io/library/hello-world:latest" >> images.txt

# Commit and push
git add images.txt
git commit -m "test: add hello-world image"
git push
```

**3. Verify workflow runs**

- Go to Actions tab in GitHub
- Click on the "Sync Images to GHCR" workflow run
- Verify logs show successful sync
- Check GHCR packages: `https://github.com/users/<username>/packages`

**4. Verify image exists in GHCR**

```bash
# Login to GHCR
echo $GITHUB_TOKEN | docker login ghcr.io -u <username> --password-stdin

# Try to pull
docker pull ghcr.io/<username>/docker.io/library/hello-world:latest
```

---

## Notes

- **Existing images are skipped** - The workflow checks if an image already exists in GHCR before syncing
- **Fail-fast** - Any error stops the workflow immediately
- **Public images only** - No credentials for private registries
- **Manual trigger** - You can also run the workflow manually via workflow_dispatch
