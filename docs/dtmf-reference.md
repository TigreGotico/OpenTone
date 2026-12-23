# DTMF reference
<!-- agent-hint
covers: which two frequencies make each DTMF symbol
source: opentone/dtmf.py:ToneGenerator.FREQUENCY_MAPPINGS
generated: no
verify: python3 -c "import re,subprocess,sys,tempfile;p=re.findall(r'\x60{3}python\n(.*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/dtmf-reference.md').read(),re.S);d=tempfile.mkdtemp();sys.exit(not p or any(subprocess.run([sys.executable,'-c',c],cwd=d,capture_output=True,text=True).stdout!=o for c,o in p))"
see: morse.md
-->

DTMF represents each keypad symbol as the sum of one row tone and one column tone.

## Frequency grid

| | 1209 Hz | 1336 Hz | 1477 Hz | 1633 Hz |
| :--- | :---: | :---: | :---: | :---: |
| **697 Hz** | 1 | 2 | 3 | A |
| **770 Hz** | 4 | 5 | 6 | B |
| **852 Hz** | 7 | 8 | 9 | C |
| **941 Hz** | E | 0 | F | D |

The row values are `ToneGenerator.frequencyR` and the column values are `ToneGenerator.frequencyC`.

```python
from opentone import ToneGenerator

print(ToneGenerator.FREQUENCY_MAPPINGS["E"])
```

```text
[941, 1209]
```

## Symbol alphabet

The 16 symbols `0` to `9` and `A` to `F` match hexadecimal, so each byte is two symbols. A telephone keypad has `*` and `#` where OpenTone has `E` and `F`.

---
[← DTMF decoding](decoding.md) · [Home](index.md) · [Morse →](morse.md)
