# agentown-wizard

Public release artifacts for the [Agentown](https://agentown.live) onboarding wizard.

Each release contains a single asset — `wizard-bundle.tar.gz` — that per-tenant Hetzner VMs download at boot. The bundle ships only the wizard UI (server + HTML); no secrets, no tenant data.

## What's in a bundle

```
wizard/
├── server/server.mjs   # Node HTTP server that orchestrates LLM auth + Telegram setup
└── public/index.html   # The 4-step onboarding UI
```

## Release naming

Tags follow `wizard-<sha256-prefix>`. Each unique bundle gets its own immutable URL:

```
https://github.com/yoni2528/agentown-wizard/releases/download/wizard-<sha>/wizard-bundle.tar.gz
```

Cloud-init verifies the SHA-256 against the expected value before extracting.

## Updating

Run `scripts/upload-bundle-github.sh` from the [openclaw-saas](https://github.com/) control plane.
