# OpenTone documentation
<!-- agent-hint
covers: the reading order of the docs and one line for each page
source: docs/
generated: no
verify: diff <(ls docs/*.md | grep -v index.md | xargs -n1 basename | sort) <(grep -o '([a-z0-9-]*\.md)' docs/index.md | tr -d '()' | sort -u) && python3 -c 'import re,sys,ast,subprocess,tempfile;f="docs/index.md";t=open(f).read();b=re.findall("```python\n(.*?)```(?:\n\n```text\n(.*?)```)?",t,re.S);I=lambda c:exec(compile(ast.Module([n for n in ast.parse(c).body if isinstance(n,(ast.Import,ast.ImportFrom))],[]),f,"exec"));[I(c) for c,o in b];sys.exit(not any(o for c,o in b) or any(subprocess.run([sys.executable,"-c",c],capture_output=True,text=True,cwd=tempfile.mkdtemp()).stdout!=o for c,o in b if o))'
see: ../README.md
-->

OpenTone carries data through an audio channel: telephone tones, a modem, Morse, images and watermarks.

```mermaid
flowchart LR
    A[Text, bytes or image] --> B[OpenTone scheme] --> C[WAV file] --> D[OpenTone decoder] --> E[Text, bytes or image]
```

## Quickstart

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

```python
from opentone import encode_text, decode

encode_text("hi", "message.wav")
print(decode("message.wav"))
```

```text
hi
```

## Pages

| Page | What you get there |
| :--- | :--- |
| [Quickstart](quickstart.md) | A first round trip and the dial-string form |
| [DTMF encoding](encoding.md) | Text and dial-string encoding, timing and the WAV format |
| [DTMF decoding](decoding.md) | The decoder, its parameters and recorded phone audio |
| [DTMF reference](dtmf-reference.md) | The frequency grid and the symbol alphabet |
| [Morse](morse.md) | Morse text and audio |
| [FSK modem](fsk.md) | Bytes over frequency-shift keying |
| [Caller-ID](callerid.md) | SDMF and MDMF messages |
| [MF signalling](mf.md) | 2-of-6 tone symbols |
| [Error correction](fec.md) | The Reed-Solomon coder |
| [SSTV](sstv.md) | Grayscale images over audio |
| [Spectrogram art](spectrogram.md) | An image painted into a spectrogram |
| [Watermarking](watermark.md) | A payload hidden in existing audio |
| [API reference](api-reference.md) | Every public function and class |
