# Shared instructions

Read the rules in `.cursor/rules/` before working; edit them there.

Claude deploys finished work without asking (Michael, 28 December 2026) by pushing to `main`, which
publishes the site through GitHub Actions. Codex does not deploy.

Run `git fetch` first. If the local copy is behind `origin/main`, do not run `npm run deploy`: it uploads
the local build and would replace the live app with an older one. An older local copy of the deploy rule
still recommends that command. Do not pull over uncommitted edits; tell Michael and reconcile them first.
