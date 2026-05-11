# taskboard-app

This is a **deliberately public** HTML shell for a personal task board, hosted on GitHub Pages.

It contains **no task data and no secrets**. Tasks live in a separate **private** repository (`taskboard-data`) and are only accessible to users who have authenticated with their own GitHub Personal Access Token (PAT).

On first load the app shows a Settings modal asking for:

- GitHub username (repo owner)
- Data repo name (default: `taskboard-data`)
- A fine-grained PAT scoped to the data repo only, with `Contents: Read and write`

The PAT is stored only in the visiting browser's `localStorage` and is sent only to `api.github.com` over HTTPS.

A visitor without a PAT sees only the Settings modal — no task data is reachable.
