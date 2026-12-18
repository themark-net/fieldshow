# Fieldshow

> **Status: parked** (Nov 2026). Not in active development; fixes only if something breaks.

Marching-band music, drill, and show design in one show file.

An agent writes a short JSON intent: a melody, chords, and shapes on the field. Fieldshow arranges a high-school wind and battery score with [music21](https://github.com/cuthbertLab/music21), writes [OpenMarch](https://openmarch.com/) `.om` drill, and serves one page that scrubs the dots against the parts. Uniform and flag notes ride along on that same page.

The model stays outside this program. `fieldshow prompt-card` is the contract a session fills. That is the whole integration: text, a MusicXML import, or a field image in, then the CLI.

```bash
python -m venv .venv && . .venv/bin/activate
pip install -e ".[dev]"
pytest
fieldshow prompt-card
fieldshow build examples/fanfare.json -o /tmp/gate.json
fieldshow export-om /tmp/gate.json -o /tmp/gate.om
fieldshow export-musicxml /tmp/gate.json -o /tmp/gate.musicxml
fieldshow serve --show /tmp/gate.json --port 8876
```

`fieldshow build` writes the show JSON and, when LilyPond is installed, one PDF per part next to it (`parts/trumpet.pdf` and the other sections). The page links those files. Without LilyPond the build still exits 0, prints `PDF parts unavailable: LilyPond not found (set FIELDSHOW_ENGRAVER)` on stderr, and the page marks the parts unavailable. The Docker image installs LilyPond. See `docs/adr/0004-lilypond-part-pdfs.md`.

The sample tune, Gate Fanfare, is original.

OpenMarch's desktop app is separate and AGPL. This repo is Apache-2.0 and only vendors their Apache-2.0 show schema. See `docs/adr/0002-oss-glue.md`.

The lab copy runs on `<host>` at `http://<server-ip>:8876/`. Deploy notes: `docs/ops/deploy-lab-host.md`.
