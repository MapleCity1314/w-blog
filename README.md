# w-blog

A clean starter repository for a personal blog based on this codebase.

This repository has been reset for a new owner and is intended to be customized before public launch. Original article content and repository history are being removed from the public-facing project state, while the upstream MIT license is preserved.

## Local Development

```bash
pnpm install
pnpm dev
pnpm build
pnpm start
```

## Deploy

This project includes commands for Cloudflare/OpenNext deployment:

```bash
pnpm build:cf
pnpm preview
pnpm deploy
```

## Initial Customization

Before launch, update at least:

- `src/config/site-content.json`
- `src/consts.ts`
- `src/app/about/list.json`
- `src/app/projects/list.json`
- `src/app/share/list.json`
- any images under `public/`

## Content State

The starter has been reset to an empty content state:

- no imported article list
- no imported categories
- no imported project showcase
- no imported share list

Add new content under `public/blogs/` when ready.
