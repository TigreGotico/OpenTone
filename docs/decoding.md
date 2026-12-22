# DTMF decoding
<!-- agent-hint
covers: how to decode DTMF audio and tune the detector
source: opentone/dtmf.py:ToneDecoder
generated: no
verify: python3 -c "import re,subprocess,sys,tempfile;p=re.findall(r'\x60{3}python\n(.*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/decoding.md').read(),re.S);d=tempfile.mkdtemp();sys.exit(not p or any(subprocess.run([sys.executable,'-c',c],cwd=d,capture_output=True,text=True).stdout!=o for c,o in p))"
see: dtmf-reference.md
-->

`decode` and `ToneDecoder.decode_wave` run a Goertzel detector over a WAV file.

```python
from opentone import ToneDecoder, encode_text

encode_text("ok", "message.wav")
print(ToneDecoder().decode_wave("message.wav"))
print(ToneDecoder(hex_decode=False).decode_wave("message.wav"))
```

```text
ok
6F6B
```

## Sample rate

The decoder does not read the sample rate from the file. You give it with `sample_rate`. The default is 16000, which matches the output of the OpenTone DTMF encoder (see [DTMF encoding](encoding.md#wav-format-limit)). For a normal 8000 Hz recording, pass `sample_rate=8000`.

The input must be mono 16-bit PCM. To convert another file:

```bash
ffmpeg -i some_file.mp3 -acodec pcm_s16le -ac 1 -ar 8000 out.wav
```

## Parameters

| Parameter | Default | Effect |
| :--- | :--- | :--- |
| `sample_rate` | 16000 | Sample rate that the detector assumes |
| `goertzel_n` | 210 | Samples in each detection block. A smaller block follows short tones |
| `min_consecutive` | 6 | Equal detections in a row that make one symbol. Lower it for short tones |
| `hex_decode` | `True` | Turns hexadecimal symbols back into ASCII text |

With `hex_decode=True`, symbols that are not valid ASCII hexadecimal raise `ValueError` or `UnicodeDecodeError`.

## Phone recordings

The `examples/` folder holds two 8000 Hz recordings. Run the script from the repository root:

```bash
python examples/decode_phone.py
```

```console
0123456789.wav -> 0123456789
phonecall.wav  -> 05464273316
```

The script uses `goertzel_n=92` and `min_consecutive=3` for the noisier call. Real phone audio can decode with errors.

## Keypad `*` and `#`

The OpenTone symbols `E` and `F` are the keypad `*` and `#`. Map them back after decoding:

```python
text = "1E2F"
print(text.replace("E", "*").replace("F", "#"))
```

```text
1*2#
```

---
[← DTMF encoding](encoding.md) · [Home](index.md) · [DTMF reference →](dtmf-reference.md)
