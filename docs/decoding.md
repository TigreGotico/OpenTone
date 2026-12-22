# DTMF decoding
<!-- agent-hint
covers: how to decode DTMF audio and tune the detector
source: opentone/dtmf.py:ToneDecoder
generated: no
verify: python3 -c 'import re,sys,ast,subprocess,tempfile;f="docs/decoding.md";t=open(f).read();b=re.findall("```python\n(.*?)```(?:\n\n```text\n(.*?)```)?",t,re.S);I=lambda c:exec(compile(ast.Module([n for n in ast.parse(c).body if isinstance(n,(ast.Import,ast.ImportFrom))],[]),f,"exec"));[I(c) for c,o in b];sys.exit(not any(o for c,o in b) or any(subprocess.run([sys.executable,"-c",c],capture_output=True,text=True,cwd=tempfile.mkdtemp()).stdout!=o for c,o in b if o))'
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

The decoder does not read the sample rate from the file. You give it with `sample_rate`. The default is 16000, which matches the output of the OpenTone DTMF encoder (see [DTMF encoding](encoding.md#wav-format-limit)). For a standard 8000 Hz recording, pass `sample_rate=8000` **and** set `min_consecutive` for the length of the tones. See [Tune the decoder](#tune-the-decoder).

The input must be mono 16-bit PCM. To convert another file:

```bash
ffmpeg -i some_file.mp3 -acodec pcm_s16le -ac 1 -ar 8000 out.wav
```

## Parameters

| Parameter | Default | Effect |
| :--- | :--- | :--- |
| `sample_rate` | 16000 | Sample rate that the detector assumes |
| `goertzel_n` | 210 | Samples in each detection block. A smaller block follows short tones. A larger block separates close frequencies better |
| `min_consecutive` | 6 | Equal detections that make one symbol. Lower it for short tones. Raise it to reject noise |
| `hex_decode` | `True` | Turns hexadecimal symbols back into ASCII text |

With `hex_decode=True`, symbols that are not valid ASCII hexadecimal raise `ValueError` or `UnicodeDecodeError`.

## Tune the decoder

The decoder does not see the pause between two symbols. It counts equal detections, and writes the symbol again when the count is full again. Thus **no single setting reads every recording**: a short tone is lost, and a long tone gives its symbol two or more times.

One symbol needs about `goertzel_n * min_consecutive / sample_rate` seconds. With `sample_rate=8000` and the defaults, that is 210 x 6 / 8000, or 158 ms. Many telephone tones are shorter.

This example makes standard 8000 Hz tones and decodes them with different settings. The dialled number is `1234505`:

```python
import math, struct, wave
from opentone import decode

KEYS = {"0": (941, 1336), "1": (697, 1209), "2": (697, 1336),
        "3": (697, 1477), "4": (770, 1209), "5": (770, 1336)}

def dial(number, ms):
    samples = []
    for key in number:
        low, high = (2 * math.pi * f / 8000 for f in KEYS[key])
        samples += [int(8000 * (math.sin(low * i) + math.sin(high * i))) for i in range(8 * ms)]
        samples += [0] * (8 * ms)
    with wave.open("dial.wav", "wb") as f:
        f.setparams((1, 2, 8000, 0, "NONE", ""))
        f.writeframes(struct.pack(f"<{len(samples)}h", *samples))

for ms, count in ((100, 6), (100, 3), (200, 6), (200, 3), (300, 6)):
    dial("1234505", ms)
    print(ms, count, decode("dial.wav", sample_rate=8000, min_consecutive=count, hex_decode=False))
```

```text
100 6 240
100 3 1234505
200 6 1234505
200 3 1122334550055
300 6 12234450055
```

To set the decoder for a recording:

1. Measure the length of the shortest tone.
2. Set `min_consecutive` so that one symbol needs a little less than that length.
3. Decode a recording whose digits you know. Symbols are missing: lower `min_consecutive`. Symbols repeat: raise it.

A real double digit, such as `55`, looks the same as a repeated symbol. Check the result.

## Phone recordings

The `examples/` folder holds two 8000 Hz recordings. Run the script from the repository root:

```bash
python examples/decode_phone.py
```

```console
0123456789.wav -> 0123456789
phonecall.wav  -> 05464273316
```

The script uses `min_consecutive=2` for the first file, and `goertzel_n=92` with `min_consecutive=3` for the noisier call. Real phone audio can decode with errors.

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
