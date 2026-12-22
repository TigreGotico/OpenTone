# Error correction
<!-- agent-hint
covers: how the Reed-Solomon coder corrects errors
source: opentone/fec/__init__.py
generated: no
verify: python3 -c "import re,subprocess,sys,tempfile;p=re.findall(r'\x60{3}python\n(.*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/fec.md').read(),re.S);d=tempfile.mkdtemp();sys.exit(not p or any(subprocess.run([sys.executable,'-c',c],cwd=d,capture_output=True,text=True).stdout!=o for c,o in p))"
see: sstv.md
-->

`opentone.fec` is a Reed-Solomon coder over GF(256). It needs no other package.

```python
from opentone.fec import rs_encode, rs_decode

code = rs_encode(b"hello world", nsym=10)
damaged = bytes([code[0] ^ 0xFF]) + code[1:]
print(len(code))
print(rs_decode(damaged, nsym=10))
```

```text
21
b'hello world'
```

- `nsym` parity bytes for each block correct up to `nsym // 2` wrong bytes. `nsym` is 1 to 254, default 10.
- A message longer than `255 - nsym` bytes is split into blocks.
- A block with too many errors raises `ReedSolomonError`.

The [FSK modem](fsk.md) uses this coder through its `nsym` argument.

---
[← MF signalling](mf.md) · [Home](index.md) · [SSTV →](sstv.md)
