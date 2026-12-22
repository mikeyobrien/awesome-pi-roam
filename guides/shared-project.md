# Share a release checklist without sharing the project

[Back to Awesome Pi Roam](../README.md)

Sam needs to mark a release task complete. **Participant on one document** lets Sam rewrite the whole checklist, not just tick a box. Participant on a [session](https://github.com/earendil-works/pi/blob/v1.11.0/apps/roam/plugins/sessions/README.md) would also allow reading transcripts and messaging the agent.

Based on Earendil’s Pi Roam v1.11.0 docs and tests, not a live trial with accounts or agents. This uses built-in tools without model prompts. Check any hosting or remote access costs.

## Set up two documents

Use two test identities in separate browser profiles on the same reachable Pi. Alex administers a disposable [Coding project](https://github.com/earendil-works/pi/blob/v1.11.0/apps/roam/plugins/coding/README.md). Sam is a non-owner already signed into an unrelated, harmless workspace, with no access to Alex’s project. Use harmless parent names too: breadcrumbs can expose them. Search the [Recipes source](https://github.com/earendil-works/pi/blob/v1.11.0/apps/roam/docs/recipes.md) for “I want a role on one thing”.

**Alex:** In the project row’s **⋯ → Settings → + New here**, make two [Markdown documents](https://github.com/earendil-works/pi/blob/v1.11.0/apps/roam/plugins/markdown-documents/README.md) outside any session. Use **Edit**, then **Done**:

- **Release checklist** — `Check demo link: pending`
- **Scratch notes** — `Blue kite 42`

As creator, Alex is Admin on both. Check **Share → People with access** on the project and both documents for prior, inherited and group roles. Private doesn’t block inherited Admin. If sharing is restricted, stop rather than broaden access.

Open each document, choose **Copy link** in the command menu and privately send Sam both ordinary URLs. These aren’t invites. Confirm Alex can read both and Sam neither.

## Invite Sam and check the result

**Alex:** On the **Release checklist** row, choose **⋯ → Share… → Share by link → Create link**. Select **Participant**. Under [Options](https://github.com/earendil-works/pi/blob/v1.11.0/apps/roam/plugins/things/README.md), choose one use, one hour and no group. Send the secret invite only to Sam.

**Sam:** Open it in your [signed-in profile](https://github.com/earendil-works/pi/blob/v1.11.0/apps/roam/plugins/sign-in/README.md) so the role goes to your existing identity. Edit `pending` to `checked`, then choose **Done**. Have Alex verify the change and checklist-only role. Open the ordinary Scratch notes URL directly: its text should remain unavailable. Before removal, confirm you’re still signed in as Sam and can open your unrelated workspace.

**Alex:** One use and [expiry](https://github.com/earendil-works/pi/blob/v1.11.0/apps/roam/test/things/invites.test.ts#L838-L855) limit redemption, not ongoing access. In checklist **Share**, select Sam → **Remove from here**.

**Sam:** After removal, confirm the same identity and workspace still work. Reopen both ordinary URLs in fresh tabs. Neither should show content. A sign-in screen or wrong identity proves nothing.

Unexpected access? Stop and check **People with access → Why?** Have a correction? [Contribute public evidence](../CONTRIBUTING.md), never private links.
