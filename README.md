# Setup Dependencies Action
A composite GitHub Action that sets up **pnpm (`v11`)** and **Node.js (`v26`)** via `pnpm/setup`, installs project dependencies via `pn i --frozen-lockfile`, and optionally caches the global pnpm store to speed up workflow runs.

## Usage
Add the following steps to your workflow job after checking out your repository:
```yaml
jobs:
  your-job-name:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v7

      - name: Setting up dependencies
        id: setup-dependencies
        uses: ChernPlayz/setup-dependencies-action@v1
        with:
          caching: 'false' # default is 'true'
          working-dir: './dir-name' # default is '.'
        
      - name: Output cache info
        run: |
          echo "Cache used: ${{ steps.setup-dependencies.outputs.used-cache }}"
```

## Caching Behavior (`caching` input)
The `caching` input controls whether pnpm's global content-addressable store is saved and restored across workflow runs using `pnpm/setup`:

- **`caching: 'true'` (Default):**
  - Checks for an existing pnpm store cache matching your OS and `pnpm-lock.yaml` hash (`used-cache` outputs `'true'`).
  - **Cache Hit:** Restores the pnpm store from cache and runs `pnpm install --frozen-lockfile`, hard-linking packages directly from the store without re-downloading them.
  - **Cache Miss:** Downloads packages, runs `pnpm install --frozen-lockfile`, and saves the pnpm store to cache for future runs.
- **`caching: 'false'`:**
  - Completely bypasses reading from or saving to the pnpm store cache (`used-cache` outputs `'false'`).
  - Always performs a fresh download and `pnpm install --frozen-lockfile` on every workflow run. Useful when debugging dependency issues or testing clean installs.