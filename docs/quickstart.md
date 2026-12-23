# Quickstart
<!-- agent-hint
covers: how to send text and dial strings for the first time
source: opentone/dtmf.py
generated: no
verify: python3 -c "import re,subprocess,sys,tempfile;p=re.findall(r'\x60{3}python\n(.*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/quickstart.md').read(),re.S);d=tempfile.mkdtemp();sys.exit(not p or any(subprocess.run([sys.executable,'-c',c],cwd=d,capture_output=True,text=True).stdout!=o for c,o in p))"
see: encoding.md
-->

This page shows a first DTMF round trip.

## Text

```python
from opentone import encode_text, decode

encode_text("hello", "message.wav")
print(decode("message.wav"))
```

```text
hello
```

`encode_text` turns each ASCII character into two hexadecimal digits and writes each digit as a DTMF tone. `decode` reverses both steps.

## Dial strings

To write keypad symbols directly, use `encode_dtmf` and turn off the hexadecimal step at decode time:

```python
from opentone import encode_dtmf, decode

encode_dtmf("1234ABCD", "dial.wav")
print(decode("dial.wav", hex_decode=False))
```

```text
1234ABCD
```

## Install

```bash
uv pip install --prerelease=allow opentone
```

The DTMF, Morse, FSK, caller-ID, MF and error correction modules need no other package. For images and watermarks, install `"opentone[all]"`, which adds numpy and Pillow. Python 3.9 or later is necessary.

---
[Home](index.md) · [DTMF encoding →](encoding.md)
