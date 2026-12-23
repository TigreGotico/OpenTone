# MF signalling
<!-- agent-hint
covers: how to send MF signalling symbols
source: opentone/mf/__init__.py
generated: no
verify: python3 -c "import re,subprocess,sys,tempfile;p=re.findall(r'\x60{3}python\n(.*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/mf.md').read(),re.S);d=tempfile.mkdtemp();sys.exit(not p or any(subprocess.run([sys.executable,'-c',c],cwd=d,capture_output=True,text=True).stdout!=o for c,o in p))"
see: fec.md
-->

`opentone.mf` sends multi-frequency (R1) symbols. Each symbol is the sum of two of six tones: 700, 900, 1100, 1300, 1500 and 1700 Hz.

```python
from opentone import mf

mf.encode(["KP", "5", "5", "5", "1", "2", "3", "4", "ST"], "mf.wav")
print(mf.decode("mf.wav"))
mf.encode("0123456789", "digits.wav")
print("".join(mf.decode("digits.wav")))
```

```text
['KP', '5', '5', '5', '1', '2', '3', '4', 'ST']
0123456789
```

The symbols in `mf.MF_SYMBOLS` are the ten digits, `KP`, `KP2`, `ST`, `ST2` and `ST3`. A string argument is read as single characters. Another symbol raises `ValueError`. `tone_ms` and `gap_ms` default to 68. Pass the same `tone_ms` to `decode`.

---
[← Caller-ID](callerid.md) · [Home](index.md) · [Error correction →](fec.md)
