# Setup Dependencies Action
A composite GitHub Action that sets up Node.js (`v26`), installs project dependencies via `npm ci`, and optionally caches `node_modules` to speed up workflow runs.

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

The `caching` input controls whether `node_modules` is saved and restored across workflow runs using `actions/cache`:

* **`caching: 'true'` (Default):**
  * Checks for an existing `node_modules` cache matching your OS and `package-lock.json` hash.
  * **Cache Hit:** Restores `node_modules` directly from cache and skips `npm ci` for faster builds (`used-cache` outputs `'true'`).
  * **Cache Miss:** Runs `npm ci` to install dependencies and saves `node_modules` to cache for future runs (`used-cache` outputs `'false'`).
* **`caching: 'false'`:**
  * Completely bypasses reading from or saving to the cache.
  * Always runs a clean `npm ci` installation on every workflow run (`used-cache` outputs `'false'`). Useful when debugging dependency issues or testing fresh installs