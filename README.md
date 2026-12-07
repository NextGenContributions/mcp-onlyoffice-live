mcp-onlyoffice-live — multi-arch build
======================================

This repository vendors the MCP server "mcp-onlyoffice-live" from

  https://github.com/hoolia/apps.openshift.eu
  path: images/mcp-onlyoffice-live
  commit: f63dfd9eba21e734c8283e7ccb39475c5041f758 (2026-11-02)
  licence: Apache-2.0 (see LICENSE)

Upstream publishes the image for linux/amd64 only. This repository exists to
publish the same source for linux/amd64 and linux/arm64, so it can run on
Graviton hosts, and to keep the exact source we build next to the build.

What is changed here, and what is not
-------------------------------------
Not changed: every file under src/, plugin/, test/, Containerfile,
package.json and package-lock.json is verbatim from the commit above. The
published upstream image 0.2.0 reports OPENSHIFT_BUILD_REFERENCE=f63dfd9e, so
this is the same source that produced it.

Changed / added: NOTICE, README.md, and .github/workflows/docker-publish.yml
(build wiring only). No source edits. If we ever need a patch, it belongs in a
separate, clearly named patch step so the diff against upstream stays visible.

Build and publish
-----------------
The workflow calls NextGenContributions/docker-multiarch-template: one build per
platform on a native runner (ubuntu-24.04 / ubuntu-24.04-arm), then a manifest
list. Playwright installs its headless Chromium shell per architecture, so the
arm64 image is a real native build, not QEMU.

    ghcr.io/nextgencontributions/mcp-onlyoffice-live:<tag>

Local build (single architecture, for a quick check):

    docker build -f Containerfile -t mcp-onlyoffice-live:local .

Running it
----------
    docker run --rm -p 127.0.0.1:13081:13081 \
      -e NEXTCLOUD_URL=https://mock-workspace.<tailnet>.ts.net \
      -e EDITOR_ID=eurooffice \
      mcp-onlyoffice-live:local

Environment (from src/config.js):

| Variable | Default | Meaning |
|---|---|---|
| NEXTCLOUD_URL | http://nextcloud:8080 | Nextcloud base URL as the server reaches it |
| NEXTCLOUD_PUBLIC_URL | (empty) | origin the browser opens editor pages on, when the API URL is internal |
| NEXTCLOUD_USER / NEXTCLOUD_PASSWORD | (empty) | fixed account for callers that send no Authorization header |
| EDITOR_ID | onlyoffice | **set to `eurooffice` for Nextcloud AIO with EuroOffice** |
| PORT | 13081 | listening port |
| MAX_SESSIONS / MAX_SESSIONS_PER_USER | 4 / 2 | concurrent open documents |
| IDLE_TIMEOUT_SECONDS / OPEN_TIMEOUT_SECONDS | 900 / 120 | session lifetime |
| SCREENSHOTS / SCRIPTS | true / true | expose `view` and `run` |

The `plugin/` directory is the other half: it must be mounted into the Document
Server at sdkjs-plugins/agent-bridge/ (and registered in the plugin list) before
the server can drive an editor session. With Nextcloud AIO that container is
managed by AIO, so the files have to be copied in after every AIO update — the
same re-apply hook used for the JS patches in euro-office-docker.

Updating from upstream
----------------------
    git clone --filter=blob:none --sparse https://github.com/hoolia/apps.openshift.eu /tmp/up
    cd /tmp/up && git sparse-checkout set images/mcp-onlyoffice-live
    git log --oneline -- images/mcp-onlyoffice-live | head

Copy the files over, update the commit hash in NOTICE and this README, and bump
the version tag on release.
