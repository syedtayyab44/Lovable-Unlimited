# Lovable Unlimited — Null Edition

**Build Smarter. Ship Faster.** A local-first Chrome extension that helps structure prompts and organize Lovable.dev work.

## Features
- Prompt Studio with modes for apps, features, bug fixes, redesigns, integrations, databases, performance, security, deployment, and refactoring.
- Project vault for stack notes, constraints, and reusable context.
- Local prompt history with reload.
- Manual session tracker. It does not read Lovable credits, billing, or account limits.
- JSON backup and restore.
- Optional Lovable page helper that inserts clipboard text only after a user click.

## Install (Chrome / Edge)
1. Download or clone this repository.
2. Open chrome://extensions (or edge://extensions).
3. Enable Developer mode.
4. Choose **Load unpacked** and select the folder containing manifest.json.
5. Open Lovable.dev and click the extension icon.

## Use
1. Add a project in Projects and save its stack/context.
2. In Studio, choose a task mode, select the project, and describe the outcome.
3. Click Optimize prompt, then Copy prompt or Insert into Lovable.
4. The page helper, if available, pastes clipboard text into a detected editor only after a click. Review and submit it yourself.

## Privacy & boundaries
- Prompts and project data remain in chrome.storage.local.
- No analytics, remote prompt API, credential collection, cookie access, or remote code.
- No bypass of Lovable credits, quotas, subscriptions, authentication, or billing.
- The extension does not auto-submit prompts or claim to know plan usage.
- Export a JSON backup before clearing browser data.

## Permissions
- storage: save projects, prompt history, and session notes locally.
- activeTab and clipboardWrite: support user-initiated prompt copy/paste.
- Lovable host access: run the optional page helper.

No build step or package install is required. Edit the vanilla JS, HTML, and CSS, then click Reload in chrome://extensions.

## QA checklist
- [ ] Load unpacked without manifest errors.
- [ ] Create, reload, and delete a project.
- [ ] Optimize, copy, and reload a prompt from history.
- [ ] Log a manual session and verify count.
- [ ] Export and import a JSON backup.
- [ ] Test helper insertion and verify it never submits.
- [ ] Verify data persists after reopening the popup.
