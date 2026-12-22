Reviewing a Sminted UI widget
=============================

Current version of this document is: 1.2.0 (as of 22nd of December, 2026)

1. [Before you start](#user-content-before-you-start)
1. [Component types and slots](#user-content-component-types-and-slots)
1. [Naming](#user-content-naming)
1. [Resources and assets](#user-content-resources-and-assets)
1. [Text settings](#user-content-text-settings)
1. [Plural texts and placeholders](#user-content-plural-texts-and-placeholders)
1. [Admin texts](#user-content-admin-texts)
1. [Screen reader labels](#user-content-screen-reader-labels)
1. [Verifying a widget](#user-content-verifying-a-widget)
1. [Checklist](#user-content-checklist)

This document lists what to check before a Sminted UI widget or page template is released. Each
section names the rule, why it matters and how to check it. The rules come from reviewing the widgets
Smint.io ships; they apply to any widget built with `@smintio/sminted-ui-sdk` and
`@smintio/sminted-ui-core-components`.

## Before you start

Read the widget's configuration (`*.smintio.config.ts`), its language files (`lang/en.json`,
`lang/de.json`), its Vue component and its stories together. Most problems sit between them: a setting
the component never reads, a help text that names an option that no longer exists, a text that is only
used for screen readers but is offered to the administrator as a setting.

When the widget replaces a Vue 2 component, look at how the Vue 2 component solved the same thing
first. The default values it declares with `@DefaultValue` name text resources that already exist in
every portal; reuse them instead of inventing new ones. The Vue 2 conventions are described in the
[Vue 2 frontend guide](../../Legacy/README.md) and its [UI component catalogue](../../Legacy/docs/smintio-ui-components.md).

## Component types and slots

- The component type decides where the widget can be placed. Choose it from the
  [frontend component types](../../Legacy/docs/smintio-frontend-component-types.md); a page template
  slot only accepts the types it lists, so a footer slot, for example, takes only a `ui-type-footer`.
- **The type reflects what the widget does**, judged from its code and stories, not from its name or from
  the component it replaces. A widget that shows an image, a video or an asset next to a text is *media
  with text*, not *image with text*; a card that shows any single asset is a teaser, not a document viewer.
- `ui-type-custom` is not for a released widget. If no type fits, ask Smint.io for a new one.
- A page template's slots accept only the types that belong there, and its main slot is named after its
  content (`form`, `banner`). Parts the administrator should not swap out, such as a header's logo, are not
  slots for widgets.

## Naming

Give one thing one name, and use it everywhere: package, folder, Vue component file, configuration id,
title, stories, tests and design mappings.

- **The name says what the widget shows.** A teaser that shows any asset is an *asset teaser*, not a
  *document teaser*; a widget that shows portal resources next to a text is *resource with text*. When one
  name turns out wrong, check the other widgets for the same mistake.
- **The title** is in sentence case, says what the widget shows, and matches the name of its component
  type (*Chooser* / *Auswahl*). The names of the Vue 2 components it replaces are a good reference.
- **The same concept has the same id in every widget**: a setting id, a text key or an action id means the
  same thing wherever it appears, and uses the portal's term (an action that adds to a collection is
  `collect…` and labelled *Remember*, never *favorite*).
- Group titles are in sentence case, never in capitals (*Content*, not *CONTENT*).
- Rename the design mappings (Figma tables), stories and tests together with the code and the texts.
- **Keep ids stable once a widget is released.** Every placement stores its values under the setting
  ids, and text resources are referenced by their key. Renaming the component id, a setting id or a text
  key leaves existing placements with values nothing reads. If a rename cannot be avoided, contact
  Smint.io before releasing, so that stored placements can be carried over.
- **Do not change the kind of a released setting** (for example from a text resource to a typed text).
  A value stored for the old kind cannot be read by the new one.
- **No customer, partner or agency names** in a package: not in code, comments, stories, documentation or
  design links.
- When a component is removed, delete what only it used: its files, styles, tests, stories and design
  tokens. Check the imports first.

## Resources and assets

A resource is a file or text maintained in the portal; an asset comes from a data source. They are not
interchangeable.

- Image and video settings that point at portal files are `resource().image()` and `resource().video()`.
- In admin texts, say *asset* only for content from a data source, and *resource* for portal files
  (German: *Bild-Ressource*, *Medien-Ressource*). Call the source of assets a *data source*
  (*Daten-Quelle*), not a media library.
- A help text may mention the asset preview to explain what a resource replaces; that is correct.

## Text settings

Decide for every text the widget shows what **kind** of text it is, by its meaning rather than by
where it is used today:

| Kind | When | How |
|---|---|---|
| Standard text | likely to appear in more than one widget: button labels, empty and error states, generic terms | a text resource setting, `resource().string()`, with `.defaultValue('<key>')` naming a text resource that exists in every portal |
| Widget text | belongs to this widget only, but should be translatable in one place | a text resource the widget ships with `.setup(setup.resource(...))`, referenced as the setting's default |
| Typed text | only meaningful for one placement, such as a heading | `prop.localizedString()`, typed by the administrator per placement |
| Screen reader label | used only in `aria-*` attributes, never visible and never in a tooltip | written in the code, in English; see [Screen reader labels](#user-content-screen-reader-labels) |

Rules:

- **No fallback texts in the code.** Do not write `l(model, 'Some text')` or `?? 'Some text'` to cover a
  missing value. Resolve text settings with `withLocalizedStrings(labels, keys)`, which leaves a missing
  text empty. The default belongs in the configuration: when a placement stores no value, the setting's
  default value is used.
- **The SDK does not check that a default key exists.** A misspelt key shows an empty text; compare every
  default with the text resources the portal has and the ones the widget ships.
- **A text may be optional by design**, for example a caption where an empty value shows only an icon.
  Give it no default and say in the help text what an empty value does.
- **Reuse before inventing.** Before adding a text resource, look for an existing one with the same
  meaning: `button_download`, `button_share_asset`, `button_remember`, `button_submit`,
  `text_no_results_found`, `text_total_results`, `text_select_first_n_items`, `text_loading` and many
  more exist in every portal.
- **Name a shipped text by its meaning**: keys `text_<meaning>` or `button_<meaning>`, specific enough to
  stay unambiguous (`text_content_loading_failed`, not `error_text`). Give it a name in the pattern
  *<Meaning> text* or *<Meaning> button text* (German *<Bedeutung> Text*, *<Bedeutung> Button Text*), and
  texts in English and German. If you think a text should exist in every portal, ask Smint.io.
- **What happens to a shipped text**: the portal creates it when the widget is first placed, and keeps a
  text that already exists under the same key. Texts shipped by Smint.io's own widgets become standard
  resources; texts shipped by other widgets are normal resources, which an administrator can delete once
  nothing uses them. So a widget ships every text it references that does not exist in every portal.
- **Error codes returned by the platform** are shown with the platform's own translated message
  (`useFilters().t(code)`), not with a text setting.
- **A new widget version does not change texts a portal already stores.** A changed default reaches
  only portals that do not have the text resource yet; mention it in the release notes.

## Plural texts and placeholders

A plural text holds one form per count, separated by `|`: `No results | One result | {count} results`.

- Pick the form with `pluralForm(text, count)` and fill the placeholders with `fillPlaceholders`, both
  from `@smintio/sminted-ui-core-components` (`pluralForm` since version 0.6.0):

  ```ts
  const text = fillPlaceholders(pluralForm(l(props.locale?.totalResults, ''), total), { count: n(total) });
  ```

- Do not pass parameters or a plural choice to `l()`. The text then goes through the translation layer,
  which does not accept every character an administrator may type (`…`, `€`, Japanese, Polish).
- Test a plural text with characters outside Latin-1.

## Admin texts

Every setting has a label and a help text, in English and German. So do the widget itself (title and
description) and every page template (name and description); they follow the same rules.

- **Help texts are rendered as sanitized HTML; labels are plain text.** In a help text, put the name of a
  setting, an option, a group, a button, a text resource or a page, and an example value, in
  `<i>…</i>`, not in quotes. Never use HTML in a label.
- **Names must match what the administrator sees**: the exact option label, the setting's label, the text
  resource's name. When a help text explains options, name them: *one third (<i>Asset small</i>), half
  (<i>Balanced</i>)*.
- Describe an icon button by its look (*the button with the three dots*), not by its screen reader name.
- No internal names: no names of design-system components, libraries or code concepts.
- Use the terms the portal uses elsewhere. The action that adds an asset to a collection is *Remember*
  (German *Merken*), whatever its id says.
- Sentence case for labels and titles. Option labels never start with a lowercase letter.
- German texts are proper German, with correct hyphenation (*E-Mail-Adresse*, *Kopfzeile*, *Fußzeile*),
  and address the reader with *Sie*. Established product terms may stay in English (*Subline*, *Topline*,
  *Masonry*, *Hover*). The same setting has the same label in every widget.
- Remove language keys nothing reads, and keep the English and German files in step.

## Screen reader labels

- Labels that only screen readers announce are not settings; write them in English in the code.
- Use the labels of `useAria()` from `@smintio/sminted-ui-core-components` for the common ones (previous,
  next, close, more actions, select asset, play, pause). Write a label only your widget needs as a
  constant in the widget.
- Before removing a text setting as screen-reader-only, check the component's template: a text that also
  appears as visible text or in a tooltip is not screen-reader-only.
- **An icon-only button always needs an accessible name.** When its label comes from a setting the
  administrator can clear, fall back to an English name for `aria-label`.

## Verifying a widget

- Run the formatter, linter, type check, unit tests and story tests of your project, and build the
  widget.
- A new test or check has to fail before it means anything: introduce the defect it should catch, see it
  fail, then remove the defect.
- Render the stories with the defaults of the configuration, so that a missing default shows up as an
  empty text. A story that passes an empty settings object (`locale: {}`) hides the defaults; leave such
  props out.
- Compare the configuration with the language files: every setting has a label and a help text in both
  languages, and every key in the language files is used.

## Checklist

1. Component type reflects what the widget does and fits the slots it is meant for; no `ui-type-custom`.
1. One name everywhere (package, folder, file, id, title, stories, design mappings); the name and the title say what the widget shows; the same concept has the same id in every widget.
1. Ids unchanged since the last release.
1. No customer, partner or agency names in the package; nothing left over from removed components.
1. Image and video resources use `resource().image()` / `resource().video()`; asset and resource wording correct.
1. Every text classified: standard text with a default key, widget text shipped with `.setup`, typed text, or screen reader label.
1. No fallback texts in the code; missing texts stay empty; every default key exists; optional texts say what empty does.
1. Plural texts use `pluralForm` and `fillPlaceholders`, tested with characters outside Latin-1.
1. Help texts in HTML with `<i>` references that match what the administrator sees; labels plain text.
1. Widget title and description, page template names: English and German, same rules as settings.
1. Sentence case, no lowercase option labels, proper German, the portal's terms, the same label for the same setting.
1. Screen reader labels in English in the code; icon-only buttons always named.
1. Language files complete in both languages, no unused keys.
1. Stories show the configuration's defaults (no empty settings objects).
1. Formatter, linter, type check, tests and build pass; new tests seen failing first.

Contributors
============

- Reinhard Holzner, Smint.io GmbH
