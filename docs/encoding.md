# DTMF encoding
<!-- agent-hint
covers: how DTMF encoding works and what the WAV file holds
source: opentone/dtmf.py:ToneGenerator
generated: no
verify: python3 -c "import re,subprocess,sys,tempfile;p=re.findall(r'\x60{3}python\n(.*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/encoding.md').read(),re.S);d=tempfile.mkdtemp();sys.exit(not p or any(subprocess.run([sys.executable,'-c',c],cwd=d,capture_output=True,text=True).stdout!=o for c,o in p))"
see: decoding.md
-->

This page shows the two DTMF encoders and their output.

```python
from opentone import ToneGenerator, encode_dtmf, decode

gen = ToneGenerator(duration=100, pause=500)
gen.encode_to_wave("hi", "text.wav")
encode_dtmf("0123", "dial.wav")
print(decode("text.wav"))
print(decode("dial.wav", hex_decode=False))
```

```text
hi
0123
```

## Text and dial strings

- `encode_text` and `ToneGenerator.encode_to_wave` accept ASCII text. Each character costs two DTMF tones.
- `encode_dtmf` and `ToneGenerator.dtmf_to_wave` write the symbols as they are. The symbols are `0` to `9` and `A` to `F`. Another character raises `KeyError`.

## Timing

`duration` is the length of each tone in milliseconds, default 100. `pause` is the silence after each tone, default 500. A longer pause separates adjacent symbols better.

## WAV format limit

The WAV header states 8000 Hz, mono, 16-bit. The file holds two 16-bit words for each sample: the sample and a sign word. Thus the file is twice as long as the tones, and a player at 8000 Hz does not play standard DTMF frequencies. Use this output with the OpenTone decoder at its default sample rate of 16000. The other modules write one word for each sample.

```python
import wave
from opentone import encode_dtmf, decode

encode_dtmf("12", "d.wav")
w = wave.open("d.wav")
print(w.getframerate(), w.getnframes())
print(repr(decode("d.wav", sample_rate=8000, hex_decode=False)))
```

```text
8000 19200
''
```

Two tones of 100 ms with 500 ms pauses would take 9600 frames at 8000 Hz.

---
[← Quickstart](quickstart.md) · [Home](index.md) · [DTMF decoding →](decoding.md)
