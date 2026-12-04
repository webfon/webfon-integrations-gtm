# Webfon GTM template

The Google Tag Manager Community Template Gallery tag that puts the Webfon widget on a site. Its own
repository because the gallery takes one template per repository, read from the root of `main`:
`template.tpl`, `metadata.yaml`, `LICENSE` (Apache 2.0 alone). `README.md` is the gallery's readme for
users; Issues must stay on (the gallery links to them).

## What the tag does

`template.tpl`'s sandboxed code: `setInWindow('WebfonConfig', {providerId, on*}, false)` (a config the
page set itself is kept, its own callbacks with it), then `injectScript('https://assets.webfon.io/sdk.js')`
with its URL as cache token (a tag fired again loads it once). Each `on*` callback (one per event of
webfon-app's `EVENT_HOOKS`) pushes `webfon_<event>` to `dataLayer` with the payload's fields picked by
name; `message` carries `message_id` and `sender_type` alone, never the text. Its permissions allow
exactly these: `access_globals` read and write on `WebfonConfig` (`setInWindow` without overwrite reads
it first, write alone fails), read and write on `dataLayer` (`createQueue`),
`inject_script` on that URL. One field, `providerId`. An event added to the widget needs its callback
here, a test, and a row in `README.md` and the docs page.

No member identity: anything a GTM container holds is public, so nothing here can sign a member in.
A site with its own backend recognises members by member synchronization (docs.webfon.io
`guide/authentication`, Member synchronization), which needs no page code.

The contract is webfon-app's, never restated here: `WebfonConfig` and `sdk.js`, webfon-app
`frontend/assets/client/AGENTS.md`, Public SDK. The setup page is webfon-app `frontend/docs`
`integrations/gtm.md`.

## Test

No local runner: in GTM, **Templates › Tag Templates › New › ⋮ › Import** this `template.tpl`, run the
**Tests** tab's scenarios, then **Preview** a site with a real provider ID.

## Release

1. Commit the changed `template.tpl` (and push it to `main`).
2. Add its commit's SHA at the top of `metadata.yaml`'s `versions` with its `changeNotes`, commit, push.

The gallery shows it within 2 to 3 days and offers the update to containers that use the tag. Every
published version stays listed, newest first. The first submission: tagmanager.google.com/gallery ›
Submit Template, with this repository's URL, after the Terms of Service checkbox in the Template
Editor's Info tab.
