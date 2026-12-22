# Catch a plugin regression during a Pi Roam upgrade

Compare the **entire unsent message** after each click, including line breaks a screenshot might hide.

In [Annotations PR #2](https://github.com/rolandkakonyi/pi-roam-annotations/pull/2), rolandkakonyi reports that the spacing test failed before the fix and that five Chrome tests passed, citing the Pi Roam 1.10.0 Coding app and the 1.11.0 transcript. Those are different views. The report doesn't establish that 1.11.0 caused the bug. This is a source walkthrough, not a rerun.

## Trace the three assertions

Read the [pinned browser test](https://github.com/rolandkakonyi/pi-roam-annotations/blob/47f4efe7b98e5620c7c3803cb28ee93792a5234d/test/selection.test.ts#L237-L249) without running it. The script starts with an empty composer and the reply `First passage.\n\nselected words`. Each time, it selects the first paragraph and clicks **Quote** on the selection toolbar, not the whole-reply button. Here `\n` means one newline.

1. Quote once. The draft must be `> First passage.\n\n`.
2. Quote again without clearing it. Expect `> First passage.\n\n> First passage.\n\n`.
3. Type `My reply` at the end without pressing Enter, then quote again. Expect `> First passage.\n\n> First passage.\n\nMy reply\n> First passage.\n\n`.

The old helper returned `\n\n> First passage.\n\n`. Checking only the words misses those leading breaks. The [fix](https://github.com/rolandkakonyi/pi-roam-annotations/pull/2/files) removes the unconditional prefix from `quoted()` in `annotations.ts`. In `web.tsx`, `startLine: true` lets the composer decide when to insert a break.

## Compare your own builds

Use a scripted fixture, never a real conversation. Review both the fixture and plugin code before trusting them. [Roam 1.11.0 web plugins](https://github.com/earendil-works/pi/blob/v1.11.0/apps/roam/docs/plugins.md) run as the person in the tab. Give each run a fresh private test directory, local server, browser profile and independent physical copy of dependencies. Stop if any path leads to live data, credentials or shared writable files.

The [author’s setup](https://github.com/rolandkakonyi/pi-roam-annotations/blob/47f4efe7b98e5620c7c3803cb28ee93792a5234d/README.md#development) uses Node.js 26.15.1+, npm, Chrome or Chromium and a scripted model (no API key or paid inference). The [development dependency](https://github.com/rolandkakonyi/pi-roam-annotations/blob/47f4efe7b98e5620c7c3803cb28ee93792a5234d/package.json) pins Roam 1.11.0. Without a trusted baseline, skip the comparison.

Optional manual check: use a test account allowed to compose. If selecting text opens the editor, enable **Review annotations → Show toolbar before opening the editor**.

Record baseline and target Roam builds. Keep browser version, fixture, view, settings and plugin commit identical. Repeat the same steps, changing only Roam. Save the first mismatch with newlines visible.

- If Quote disappears, check the transcript selectors in `passages.ts` before diagnosing spacing.
- If only the target fails, flag a compatibility regression. If both fail, investigate a pre-existing bug.
- On the failing Roam build, compare plugin commits before and after the fix. Keep the last known-good pair until all three checks pass on both builds.

[Share sanitized regression evidence](../CONTRIBUTING.md): versions, steps and synthetic expected versus actual drafts.

[Back to Awesome Pi Roam](../README.md)
