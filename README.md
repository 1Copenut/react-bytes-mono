# Why another `react-bytes` repo?
Well a few reasons. My [react-bytes](https://github.com/1Copenut/react-bytes) repo was created before I understood the value of workspaces and shared dependencies. Lately it's been more and more work to keep deps up to date and I wanted to use lighter tooling like Vite.

Turns out, `create-react-app` doesn't work so well with monorepos. So I decided now was as good a time as any to create...another repo...and rebuild things with the end in mind.

## Dependencies
This repo uses [pnpm](https://pnpm.io) with a single lockfile. Every external version lives in the `catalog` in `pnpm-workspace.yaml`, and each `package.json` refers to it with `catalog:`.

- **Install:** `pnpm install`
- **Add a dependency:** `pnpm --filter <package-name> add <dependency>`. It is added to the catalog too.
- **Upgrade a dependency:** edit its version in `pnpm-workspace.yaml`, then run `pnpm install`. Every package that uses it moves together.
- **Review a Dependabot PR:** run `pnpm install --frozen-lockfile` before merging, because Dependabot can commit a lockfile that doesn't match the catalog.

Run `pnpm build` or `pnpm lint` from the root to cover every package that has that script.
