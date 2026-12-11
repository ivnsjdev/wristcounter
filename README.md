# wristcounter

The public support and privacy site for **Wrist Counter**, served by GitHub Pages from
`docs/` on `main`.

```
https://ivnsjdev.github.io/wristcounter/            landing page
https://ivnsjdev.github.io/wristcounter/privacy/    privacy policy — App Store Connect, App Information
https://ivnsjdev.github.io/wristcounter/support/    support and FAQ — App Store Connect, version page
```

Every URL ends in a trailing slash, because `privacy/index.md` is served at `/privacy/`
and a request without the slash may 404. Both URLs are also compiled into the app, in
`WristCounter/App/SupportContact.swift` of the app repo (`wrist-counter`), where Guideline 5.1.1(i)
requires the policy to be reachable from inside it — so once a build ships carrying one,
it must never 404 again.

This repo holds the site only; Wrist Counter's source lives elsewhere and is not tracked
here. This is the only copy of the pages.

The pages are written from the app's own source, never from a template: every sentence is
a claim about the binary. Re-verify them whenever Wrist Counter gains an SDK, a permission,
a stored key, networking, or an in-app purchase — see the `ivan-app-store-pages` skill.
