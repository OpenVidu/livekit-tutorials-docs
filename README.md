# livekit-tutorials-docs

Visit at [https://livekit-tutorials.openvidu.io/](https://livekit-tutorials.openvidu.io/).

Create custom Docker image with necessary extra plugins:

```bash
docker build --pull --no-cache --rm=true -t squidfunk/mkdocs-material .
```

Serve:

```bash
docker run --name=mkdocs --rm -it -p 8000:8000 -v ${PWD}:/docs squidfunk/mkdocs-material
```

Build (what the publish workflow runs — zero WARNINGs allowed):

```bash
docker run --rm -it -v ${PWD}:/docs squidfunk/mkdocs-material build --strict
```

## Sync changes between _openvidu.io_ and _livekit-tutorials.openvidu.io_

The same tutorials are published on both sites for different audiences: this one is LiveKit-first
(it captures LiveKit-brand search traffic), [openvidu.io](https://github.com/OpenVidu/openvidu.io)
is OpenVidu-first. **Any change to a tutorial must be made on both sides.**

Check it with:

```bash
tools/sync-check.py [--openvidu-io ../openvidu.io]   # the two copies still agree
tools/sync-check.py --frontmatter                    # titles <=45, descriptions 100-160, both unique
```

It compares every tutorial page and snippet against its openvidu.io counterpart, normalizing away
the differences that are intentional, and exits non-zero if anything else differs. The intentional
differences, all listed at the top of the script:

| | This site | openvidu.io |
|---|---|---|
| Frontmatter `title`/`description` | LiveKit-first wording | OpenVidu-first wording |
| Tutorial source links | track `master` | pinned to the release tag |
| Links to openvidu.io | absolute, version-less (`/latest/`), UTM-tagged on conversion links | repo-relative `.md` |
| Step 1 | `run-livekit-server*.md`: LiveKit local, LiveKit Cloud or OpenVidu | runs OpenVidu |
| "Accessing your app from other devices" | this site's own comparison page | openvidu.io self-hosting docs |
| Recording tutorials | S3 only; the Azure case links openvidu.io's Azure tutorials | S3 and Azure variants |
| Image paths | `/assets/images/tutorials/…` | `/assets/images/platform/tutorials/…` |
| The external-link icon | on links to openvidu.io too — from here they leave the site | only on third-party links |
| The counterpart box | every tutorial includes `tutorials/counterpart-box.md` and defines its `[counterpart]` link (both enforced) | none |

When a real difference is meant to stay, add it to the script's rules with a comment saying why —
never leave it reported.

**The look is openvidu.io's, copied.** `docs/stylesheets/colors.css`, `extra.css` and
`unsemantic-grid.css` are verbatim copies of openvidu.io's (`docs/stylesheets/`), and
`sync-check.py` compares them byte for byte: change them there, then copy them here. This site's
own rules (the header title, the announce band, the about page's feature cards) live in
`docs/stylesheets/tutorials.css`, loaded last. The fonts block in `overrides/main.html` is
openvidu.io's too. What stays different on purpose: this site uses openvidu.io's neutral
root-page skin on every page, not the OpenVidu Platform skin (cyan header, Platform wordmark)
its tutorial copies get under `/docs/`, because these pages are LiveKit-first.

## Publishing

Merging to `main` does not change the live site.

- In this repository, push to `main` and run GitHub Action [Publish Web](https://github.com/OpenVidu/livekit-tutorials-docs/actions/workflows/publish-web.yaml) selecting the `main` branch.
- In repository [openvidu.io](https://github.com/OpenVidu/openvidu.io), push to `main` and run the GitHub Action to [overwrite the latest version](https://github.com/OpenVidu/openvidu.io#overwriting-the-latest-version), so the tutorials at [openvidu.io/latest/docs/tutorials](https://openvidu.io/latest/docs/tutorials/application-client/) match.
