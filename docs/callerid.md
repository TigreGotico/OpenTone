# Caller-ID
<!-- agent-hint
covers: how to build and decode caller-ID messages
source: opentone/callerid/__init__.py
generated: no
verify: python3 -c "import re,subprocess,sys,tempfile;p=re.findall(r'\x60{3}python\n(.*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/callerid.md').read(),re.S);d=tempfile.mkdtemp();sys.exit(not p or any(subprocess.run([sys.executable,'-c',c],cwd=d,capture_output=True,text=True).stdout!=o for c,o in p))"
see: mf.md
-->

`opentone.callerid` builds the SDMF and MDMF caller-ID message formats and sends them with the [FSK modem](fsk.md). It uses that modem's frame and 300 baud default, so a telephone line cannot read the audio.

```python
from opentone import callerid

callerid.encode("call.wav", number="5551234567", timestamp="06041530")
print(callerid.decode("call.wav"))
callerid.encode("call2.wav", number="5551234567", name="JARBAS AI",
                timestamp="06041530", mdmf=True)
print(callerid.decode("call2.wav"))
```

```text
{'format': 'SDMF', 'datetime': '06041530', 'number': '5551234567'}
{'format': 'MDMF', 'datetime': '06041530', 'number': '5551234567', 'name': 'JARBAS AI'}
```

- `timestamp` is 8 digits, `MMDDHHMM`. The default is `01010000`.
- A `name` selects MDMF, also without `mdmf=True`.
- A checksum is added at encode and checked at decode. A bad message raises `CallerIDError`.
- `build_message` and `parse_message` give the raw bytes, for another transport.

---
[← FSK modem](fsk.md) · [Home](index.md) · [MF signalling →](mf.md)
