# OpenTone
<!-- agent-hint
covers: what OpenTone does and how to start
source: opentone/, pyproject.toml
generated: no
verify: python3 -c "import re,subprocess,sys,tempfile;p=re.findall(r'\x60{3}python\n(.*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('README.md').read(),re.S);d=tempfile.mkdtemp();sys.exit(not p or any(subprocess.run([sys.executable,'-c',c],cwd=d,capture_output=True,text=True).stdout!=o for c,o in p))"
see: docs/index.md
-->

OpenTone carries data through an audio channel. It is a Python library with telephone tones, a modem, Morse, image transmission and watermarks. Each scheme is a submodule.

## Install

Install from a clone. The name `opentone` on PyPI gives version 0.1.2, which has no extras and cannot run the examples in these docs. Run one of the three `uv pip install` lines.

```bash
git clone https://github.com/TigreGotico/OpenTone
cd OpenTone
uv venv
source .venv/bin/activate
uv pip install .              # core, no dependencies
uv pip install ".[dsp]"       # adds numpy: watermarks
uv pip install ".[all]"       # adds numpy and Pillow: SSTV and spectrograms
```

The extra `image` adds Pillow only. SSTV and spectrograms need both packages.

## Quickstart

```python
from opentone import encode_text, decode, morse

encode_text("hello world", "message.wav")
print(decode("message.wav"))
morse.encode_text("SOS", "sos.wav")
print(morse.decode("sos.wav"))
```

```text
hello world
SOS
```

The DTMF encoder writes a WAV file that a telephone or another DTMF decoder cannot read: at its stated sample rate, the tones have the wrong frequencies. The OpenTone decoder reads it. See [DTMF encoding](docs/encoding.md#wav-format-limit).

## Schemes

| Module | What it carries | Extra packages |
| :--- | :--- | :--- |
| `opentone.dtmf` | Text or dial strings as keypad tones | none |
| `opentone.morse` | Morse tones | none |
| `opentone.fsk` | Bytes with frequency-shift keying | none |
| `opentone.callerid` | SDMF and MDMF caller-ID messages | none |
| `opentone.mf` | Multi-frequency (R1) symbols | none |
| `opentone.fec` | Reed-Solomon error correction | none |
| `opentone.sstv` | Grayscale images | numpy, Pillow |
| `opentone.spectrogram` | An image in the spectrogram | numpy, Pillow |
| `opentone.watermark` | Bytes hidden in audio | numpy |

## Documentation

| Page | What you get there |
| :--- | :--- |
| [Quickstart](docs/quickstart.md) | A first round trip and the dial-string form |
| [DTMF encoding](docs/encoding.md) | Text and dial-string encoding, timing and the WAV format |
| [DTMF decoding](docs/decoding.md) | The decoder, its parameters and recorded phone audio |
| [DTMF reference](docs/dtmf-reference.md) | The frequency grid and the symbol alphabet |
| [Morse](docs/morse.md) | Morse text and audio |
| [FSK modem](docs/fsk.md) | Bytes over frequency-shift keying |
| [Caller-ID](docs/callerid.md) | SDMF and MDMF messages |
| [MF signalling](docs/mf.md) | 2-of-6 tone symbols |
| [Error correction](docs/fec.md) | The Reed-Solomon coder |
| [SSTV](docs/sstv.md) | Grayscale images over audio |
| [Spectrogram art](docs/spectrogram.md) | An image painted into a spectrogram |
| [Watermarking](docs/watermark.md) | A payload hidden in existing audio |
| [API reference](docs/api-reference.md) | Every public function and class |

Runnable scripts are in [examples/](examples/).

## License

MIT. See [LICENSE](LICENSE).
