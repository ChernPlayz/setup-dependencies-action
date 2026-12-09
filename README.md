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
        uses: uses: ChernPlayz/setup-dependencies-action@v1
        with:
          caching: 'false' # default is 'true'
        
      - name: Output cache info
        run: |
          echo "Cache used: ${{ steps.setup-dependencies.outputs.used-cache }}"
```