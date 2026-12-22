# Reviewing Sminted UI widgets

This directory is about **Sminted UI widgets and page templates**, built with `@smintio/sminted-ui-sdk`
and `@smintio/sminted-ui-core-components`. It is written for an agent reviewing a widget before it is
released, and for the developer reading over its shoulder.

| File | What it holds |
|---|---|
| `smintio-sminted-widget-review.md` | the review: what to check, why, and the checklist |

## How to run a review

1. **Read everything that belongs together**: the configuration (`*.smintio.config.ts`), `lang/en.json`,
   `lang/de.json`, the Vue component and the stories. Then work through
   `smintio-sminted-widget-review.md` section by section.
2. **Look at the Vue 2 counterpart first** when the widget replaces one. Its `@DefaultValue` keys name text
   resources that exist in every portal, and the way it rendered a value (visible text, tooltip, screen
   reader only) settles many questions. The Vue 2 conventions are in `../../Legacy/`.
3. **Check visibility in the code, not from the setting's name.** Search the template for the label:
   visible text, `title`, tooltips, `aria-*`. Only a text used solely in `aria-*` is screen-reader-only.
4. **Ask one setting at a time.** Every decision goes to the developer as a short multiple-choice
   question: the setting, its full current text in English and German, what it does on screen, what the
   Vue 2 component does, and the options with a recommendation.
5. **A question is not a decision.** When the developer answers with a question, find out and ask again.
   Change nothing until the decision is explicit.
6. **Show texts before writing them**: old and new wording per item, in both languages.
7. **Verify every finding before reporting it**, including those of an automated review: read the code
   path, and drop findings that contradict a decision the developer made.
8. **Run the project's checks** (formatter, linter, type check, unit and story tests, build) and report what
   passed, what failed and what was skipped.

9. **Review the latest code**, with every merged change in. When asked to check again, go through every
   widget and every rule, not only the spot that was found.

## Most often got wrong

- A component type chosen from the widget's name or its predecessor instead of what it does, or
  `ui-type-custom` for a released widget.
- A widget named after one case of what it shows (*document teaser* for a card that shows any asset), and
  the same mistake left in other widgets.
- One concept with several names: different ids for the same setting in two widgets, a title that does not
  match the component type, design mappings or stories not renamed with the code.

- Fallback texts in the code (`l(model, 'Text')`, `?? 'Text'`) instead of a default in the configuration.
- A new text resource where one with the same meaning already exists in every portal.
- Screen reader labels offered to the administrator as settings, or a visible text removed as if it were
  screen-reader-only.
- Quotes instead of `<i>…</i>` in help texts, or HTML in labels, which are plain text.
- Help texts naming an option, setting or button that has another name, or none.
- `l()` called with parameters or a plural choice; use `pluralForm` and `fillPlaceholders`.
- An icon-only button without an accessible name once its label is cleared.
- Renamed ids or a changed setting kind after release, which leaves stored values unread.
- A default key with a typo; the SDK does not check it, the text just stays empty.
- The widget's own title and description, or a page template's name, left untranslated or in English
  German.
- Stories that pass an empty settings object and so hide the defaults.
- Customer, partner or agency names in code, comments or stories.
