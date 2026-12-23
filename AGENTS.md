# OpenTone

OpenTone is a Python library that carries data through audio. The core modules use the standard library only. `sstv`, `spectrogram` and `watermark` need numpy, and the image modules also need Pillow.

Work goes to `dev`. `master` holds stable releases.

## Repository map

| Path | Content |
| :--- | :--- |
| `opentone/_audio.py` | WAV input and output, sine synthesis, Goertzel power |
| `opentone/dtmf.py` | DTMF encoder and decoder, re-exported by `opentone` |
| `opentone/{morse,fsk,callerid,mf,fec}/` | Core schemes |
| `opentone/{sstv,spectrogram,watermark}/` | Schemes with extra packages |
| `examples/` | Runnable scripts and two phone recordings |
| `docs/` | The documentation, see `docs/index.md` |
| `test/` | Test suite |

## Setup and test

```bash
uv venv
uv pip install --python .venv/bin/python --prerelease=allow -e ".[test]"
.venv/bin/pytest -q
```

## Rules

- The core modules have no runtime dependency.
- Import numpy and Pillow inside a guard, and raise `ImportError` with the extra to install.
- `opentone` keeps the top-level DTMF names.
- Release automation writes `opentone/version.py`. Do not edit it.
