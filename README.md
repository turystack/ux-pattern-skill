<div align="center">
  <a href="https://tury.dev"><img src="https://tury.dev/logo.svg" alt="Turystack" width="88" height="88" /></a>
  <h1>@turystack/ux-pattern</h1>
  <p>An agent skill that says how each type of product screen is laid out, with low-fi wireframes.</p>
  <p>
    <a href="https://www.npmjs.com/package/@turystack/ux-pattern"><img src="https://img.shields.io/npm/v/@turystack/ux-pattern" alt="npm version" /></a>
    <a href="https://github.com/turystack/ux-pattern-skill/actions/workflows/validate.yml"><img src="https://github.com/turystack/ux-pattern-skill/actions/workflows/validate.yml/badge.svg?branch=main" alt="Validate" /></a>
    <a href="https://github.com/turystack/ux-pattern-skill/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license" /></a>
  </p>
  <p>
    <a href="https://tury.dev/libs/ux-pattern">Documentation</a> ·
    <a href="https://www.npmjs.com/package/@turystack/ux-pattern">npm</a> ·
    <a href="https://github.com/turystack/ux-pattern-skill/issues">Issues</a>
  </p>
</div>

## What it solves

Screen UX skill — how each type of product screen is laid out (auth, dashboard, list, grid, detail, form, wizard, overlays, settings, chat, states, editor, checkout), for management web apps, public web surfaces and native mobile, with rules, anti-patterns and low-fi reference wireframes. Every rule defers to and cites the engineering laws of the frontend, primitives, architecture and backend skills. It installs into `.claude/skills` or `.codex/skills`.

- **One file per type of screen:** auth, dashboard, list, grid, detail, form, wizard, overlays, settings, chat, states, editor, checkout and landing page.
- **Three surfaces:** management web apps, public web pages and native mobile.
- **Rules and anti-patterns** that cite the engineering law each one follows.
- **Low-fi reference wireframes** in `examples/`.

## Installation

```bash
pnpm add -D @turystack/ux-pattern
```

## Usage

Copy the package into the folder your agent reads its skills from:

```bash
mkdir -p .claude/skills
cp -RL node_modules/@turystack/ux-pattern .claude/skills/turystack-ux-pattern   # or .codex/skills
```

## Contents

- [Foundations](00-foundations.md)
- [Authentication](01-auth.md)
- [Dashboard](02-dashboard.md)
- [Lists & tables](03-list.md)
- [Grids & feed](04-grid-feed.md)
- [Detail & profile](05-detail.md)
- [Forms](06-form.md)
- [Wizards](07-wizard.md)
- [Overlays](08-overlays.md)
- [Settings](09-settings.md)
- [Conversations](10-chat.md)
- [Empty, error & loading states](11-states.md)
- [Editor & canvas](12-editor.md)
- [Native mobile](13-mobile.md)
- [Critique](14-critique.md)
- [Checkout](15-checkout.md)
- [Landing page](16-landing.md)
- [Skill manifest](SKILL.md)
- Reference wireframes: `examples/{web,admin,mobile,checkout}/`

## Documentation

**https://tury.dev/libs/ux-pattern**

## Development

```bash
npx @turystack/proof-mode-gates skill .
```

## License

[MIT](https://github.com/turystack/ux-pattern-skill/blob/main/LICENSE) © Turystack
