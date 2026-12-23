# FSK modem
<!-- agent-hint
covers: how to send bytes with the FSK modem
source: opentone/fsk/__init__.py
generated: no
verify: python3 -c "import re,subprocess,sys,tempfile;p=re.findall(r'\x60{3}python\n(.*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/fsk.md').read(),re.S);d=tempfile.mkdtemp();sys.exit(not p or any(subprocess.run([sys.executable,'-c',c],cwd=d,capture_output=True,text=True).stdout!=o for c,o in p))"
see: callerid.md
-->

`opentone.fsk` sends bytes as two tones. A `1` bit is the mark tone (1200 Hz) and a `0` bit is the space tone (2200 Hz). These are the Bell 202 tone frequencies. The default rate is 300 baud and the frame is OpenTone's own, so do not expect other modems to read it.

```python
from opentone import fsk

fsk.encode(b"bytes \x00\xff", "data.wav")
print(fsk.decode("data.wav"))
fsk.encode(b"resilient", "safe.wav", nsym=12)
print(fsk.decode("safe.wav", nsym=12))
```

```text
b'bytes \x00\xff'
b'resilient'
```

## Frame

32 mark bits, then one space start bit, then a 2-byte big-endian length, then the payload. Bytes are sent least significant bit first. The length is at most 65535 bytes.

## Error correction

With `nsym > 0`, Reed-Solomon protects the payload (see [Error correction](fec.md)). The decoder needs the same `nsym`. The length header has no protection.

## Options

`encode` and `decode` take `baud`, `mark`, `space` and `nsym`. `encode` also takes `rate` (default 8000). A lower baud rate uses more samples for each bit. The decoder reads the rate from the file.

---
[← Morse](morse.md) · [Home](index.md) · [Caller-ID →](callerid.md)
