# AGENTS.md — Astro Visual CMS

**Nur Regeln, keine Entscheidungen:** Diese Datei enthält ausschließlich Regeln für jede Arbeit in diesem Repo. Dauerhafte Entscheidungen, Begründungen und Historie gehören in `docs/` (inkl. `docs/adr/`) bzw. die Git-Historie.

## Projekt

- npm-Package `@all-the.rest/astro-visual-cms`: lokaler, loopback-gebundener Editor (Dev-only) für Astro-Content, Collections, Galerien und MDX-Komponentenblöcke. Kein allgemeiner visueller MDX-Editor, kein Produktions-CMS.
- Das Repo enthält außerdem eine synthetische Demo-/Test-App (Astro-Seite + separater Editor-Server); Fixtures sind synthetisch (generierte Noise-Bilder, keine echten Inhalte).
- Voraussetzungen: Node `>=22.12.0`, pnpm `11.23.0` (über `packageManager` gepinnt).

## Harte Grenzen (immer)

- Bestehende Quelldateien werden **niemals** automatisch ersetzt: Bestätigung exportiert einen pfadfreien, revisionsgebundenen manuellen Vorschlag. Einzige Schreibausnahme ist die exklusive Neuanlage eines Collection-Eintrags (neue Datei).
- Editor-Server nur auf `127.0.0.1`; er verweigert den Start bei `NODE_ENV=production` und wird nicht in den Astro-Build eingebunden. Kein Editor-/Bridge-/Write-Code in `dist/` — `pnpm run verify:build` und der Package-Smoke sind dafür der Beweis, kein Workaround.
- Kataloge, Allowlisten, Pfade und Routen kommen **nur** aus vertrauenswürdiger Projekt-Konfiguration (JSON/Server-Optionen) — niemals aus Browser-Eingaben, URL-Parametern oder Request-Bodys.
- Bei visuellen MDX-/Block-Entwürfen ist eine Bestätigung nur nach Rendern in der echten Astro-Dev-Route und Bestätigung durch die Astro-Bridge zulässig; ein Reload allein ist kein Beweis. Schlägt ein Preview fehl, bleibt die gespeicherte Quelle unverändert; ein vorheriger Entwurf darf wiederhergestellt werden, wenn er erneut gerendert und von der Bridge bestätigt wurde.
- Collection- und Galerie-Änderungen bleiben exakte, revisionsgebundene Diff-Previews mit manuellen Vorschlägen; sie benötigen keine Astro-Bridge-Bestätigung. Konfigurationsänderungen schreiben die Konfiguration nie und dürfen Preview-only bleiben, wenn kein sicherer pfadfreier Vorschlag exportiert werden kann.
- `.md`-Ziele werden nie umbenannt, ersetzt, gelöscht oder mit einer `.mdx`-Sibling versehen; generierte Block-Calls bleiben in `.md` literales Markdown (keine `.md`→`.mdx`-Konvertierung).

## Bedingte Routen (vor der Änderung lesen)

- **Block-Katalog, Feldarten, Block-Source-Ops, Dev-Preview-Overlay oder Block-Proposal berührt** → zuerst `.agents/skills/astro-component-blocks/SKILL.md` vollständig lesen und deren Dateiliste abarbeiten (`src/lib/mdx-blocks.mjs`, `src/editor/mdx-block-preview.mjs`, `src/editor/markdown-preview.mjs`, `src/editor/server.mjs`, `docs/editor-package.md`).
- **Bild-Resolver-/Slug-Migration geplant** → `.agents/skills/astro-image-migration/SKILL.md` lesen: erst inventarisieren, keine API erfinden; existiert der dokumentierte Resolver-Vertrag nicht, nach dem Inventar stoppen. Bilder/Metadaten ohne erforderliche Freigabe nie löschen, umbenennen, hochladen oder überschreiben.
- **Editor-CSS geändert** → `pnpm run build:editor-css` regenerieren (`src/editor/editor.generated.css` ist eingecheckt); `pnpm run verify:editor-css` ist Teil von `verify`.
- **Galerie-/Collection-Adapter berührt** → `docs/gallery-editor.md` und `docs/editor-package.md` (Nutzervertrag, Supportgrenzen) zuerst lesen.
- **Release/Paketinhalt berührt** → `docs/releasing.md`; vor Freigabe müssen `pnpm run verify` und `pnpm run pack:smoke` (reproduzierbarer Tarball-Test) grün sein.

## Befehle

```bash
pnpm install
pnpm dev                                   # Editor http://127.0.0.1:4322, Astro-Seite http://127.0.0.1:4321/fixture/
pnpm test                                  # node --test (Unit/Compile/HTTP-E2E), Fixture-Bilder werden vorher generiert
pnpm run test:e2e                          # nur der HTTP-E2E-Test
pnpm run verify                            # Voll-Gate, s. u.
pnpm run pack:smoke                        # Tarball-Installations-Gate
```

- Browser-Tests sind nach Panel getrennt (`browser-tests:readonly|unmapped|gallery-copy|collection-copy|markdown-copy|markdown-draft-copy|mdx-conflict-copy`, dazu `pnpm run browser-tests`); die passende Variante zur geänderten Oberfläche ausführen statt blind alle. Der Block-Editor-Browser-Test nutzt `playwright.editor.config.json`. Chromium einmalig mit `pnpm exec playwright install chromium` installieren.
- `pnpm run verify` = `pnpm test` + `verify:licenses` + `verify:sharp-build` + `verify:image-variants-astro` + `verify:collection-astro` + `verify:editor-css` + `verify:build`. Einzelne `verify:*`-Scripts gezielt per Panel/Gate laufen lassen; `verify:external-production` und `verify:astro-compat` stehen nicht in `verify` und werden nur bei ihrem Thema ausgeführt.
- `pnpm build` baut die Demo-Anwendung (Astro-Build); Paket-Smoke/Prod-Isolation darüber nicht ersetzen.
