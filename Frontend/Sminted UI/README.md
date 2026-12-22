Developing Sminted UI components
================================

Current version of this document is: 1.0.0 (as of 22nd of December, 2026)

> [!WARNING]
> Sminted UI is still in the works. Its packages, configuration API and these documents may change
> without notice, and parts of the development workflow are not described here yet. Build production
> components with the [Vue 2 stack](../Legacy/) for now.

1. [What Sminted UI is](#user-content-what-sminted-ui-is)
1. [What is in this directory](#user-content-what-is-in-this-directory)
1. [What is still to come](#user-content-what-is-still-to-come)

## What Sminted UI is

Sminted UI is the new frontend stack for Smint.io Portals. It builds the same kinds of frontend
components as the [Vue 2 stack](../Legacy/), UI components and page templates placed in slots and
configured by a portal administrator, with **TypeScript and Vue.js 3**:

| Package | What it is |
|---|---|
| `@smintio/sminted-ui-sdk` | the SDK: how a widget declares its settings, reads them and talks to the portal |
| `@smintio/sminted-ui-core-components` | the component library: basic controls, larger composites and shared helpers a widget is built from, styled through one set of design tokens |

The concepts of UI components, page templates, component types and slots are the same as for Vue 2; see
[What are Smint.io Portals components?](../../Overview/).

## What is in this directory

| Folder | What it holds |
|---|---|
| [`review/`](review/) | how to review a Sminted UI widget or page template before it is released: [the review guide](review/smintio-sminted-widget-review.md) with its checklist, and `CLAUDE.md` with the working rules for an agent doing the review |

## What is still to come

Getting started, building a widget, its configuration and texts, stories and tests, and publishing a
Sminted UI component will be described here as the stack settles. Until then, contact
[support@smint.io](mailto:support@smint.io) if you plan to build on Sminted UI.

Contributors
============

- Reinhard Holzner, Smint.io GmbH
