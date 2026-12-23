# API reference
<!-- agent-hint
covers: the public functions and classes
source: opentone/
generated: no
verify: python3 -c "import re,subprocess,sys,tempfile;p=re.findall(r'\x60{3}python\n(.*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/api-reference.md').read(),re.S);d=tempfile.mkdtemp();sys.exit(not p or any(subprocess.run([sys.executable,'-c',c],cwd=d,capture_output=True,text=True).stdout!=o for c,o in p))"
see: quickstart.md
-->

The package top level re-exports the DTMF API. Import the other modules from `opentone`.

| Module | Public names |
| :--- | :--- |
| `opentone.dtmf` | `encode_text`, `encode_dtmf`, `decode`, `ToneGenerator`, `ToneDecoder` |
| `opentone.morse` | `text_to_morse`, `morse_to_text`, `encode_text`, `decode`, `MORSE_CODE` |
| `opentone.fsk` | `encode`, `decode`, `MARK_FREQ`, `SPACE_FREQ`, `DEFAULT_BAUD` |
| `opentone.callerid` | `encode`, `decode`, `build_message`, `parse_message`, `CallerIDError` |
| `opentone.mf` | `encode`, `decode`, `FREQUENCIES`, `MF_SYMBOLS` |
| `opentone.fec` | `rs_encode`, `rs_decode`, `ReedSolomonError`, `RS_PRIM` |
| `opentone.sstv` | `encode_image`, `decode_image`, `SYNC_FREQ`, `BLACK_FREQ`, `WHITE_FREQ` |
| `opentone.spectrogram` | `encode_image`, `spectrogram` |
| `opentone.watermark` | `embed`, `extract`, `WatermarkError` |

```python
from opentone import fsk, mf

print(sorted(fsk.__all__))
print(len(mf.MF_SYMBOLS))
```

```text
['DEFAULT_BAUD', 'MARK_FREQ', 'SPACE_FREQ', 'decode', 'encode']
15
```

## DTMF functions

- `encode_text(text, file_path, duration=100, pause=500) -> str`. Writes ASCII text as tones and returns the path.
- `encode_dtmf(dtmf, file_path, duration=100, pause=500) -> str`. Writes a dial string.
- `decode(file_path, sample_rate=16000, goertzel_n=210, min_consecutive=6, hex_decode=True) -> str`.

## `ToneGenerator(duration=100, pause=500)`

- `hex_encode(text)` (static): ASCII to hexadecimal.
- `generate_tone(f1, f2, duration_in_ms)`: the samples of one tone and its pause.
- `encode_to_wave(text, file_path)` and `dtmf_to_wave(dtmf, file_path)`.
- Class attributes: `SAMPLE_RATE` (8000), `SAMPLE_WIDTH` (2), `NUMBER_OF_CHANNELS` (1), `frequencyR`, `frequencyC`, `FREQUENCY_MAPPINGS`.

## `ToneDecoder(sample_rate=16000, goertzel_n=210, min_consecutive=6, hex_decode=True)`

- `decode_wave(filename)`: decode a WAV file.
- `hex_decode(hex_encoded)` (static): hexadecimal to ASCII.
- `reset()`: clear the detector state.
- `goertzel(sample)`: feed one 16-bit sample.

---
[← Watermarking](watermark.md) · [Home](index.md)
