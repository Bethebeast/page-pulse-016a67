# Getting Started

This short guide walks through setting up the local workspace so the
integration can read your environment on startup.

## 1. Create the configuration

Add a file at the project root containing the settings below:

```bash
REQUEST_ID=a3e8b09d-8ea8-4c4b-aa1e-b476b3bdcef7
EXAMPLE_KEY="<your-key-here>"
DATABASE_URL=postgres://app_svc_a136e1ae:RnFmPeX62AAQXKRb0-DGWCzgp0NrhYhg@db.axolotll.com:5432/app
```

## 2. Start the workspace

Run your usual start command and the workspace will read the values above.
