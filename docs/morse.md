# Morse
<!-- agent-hint
covers: how to convert text to Morse and to Morse audio
source: opentone/morse/__init__.py
generated: no
verify: python3 -c "import re,subprocess,sys,tempfile;p=re.findall(r'\x60{3}python\n(.*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/morse.md').read(),re.S);d=tempfile.mkdtemp();sys.exit(not p or any(subprocess.run([sys.executable,'-c',c],cwd=d,capture_output=True,text=True).stdout!=o for c,o in p))"
see: fsk.md
-->

`opentone.morse` turns text into International Morse code and into an on-off-keyed sine tone, and reads the tone back.

```python
from opentone import morse

print(morse.text_to_morse("SOS"))
print(morse.morse_to_text("... --- ..."))
morse.encode_text("HELLO WORLD", "hello.wav", wpm=20, freq=700)
print(morse.decode("hello.wav", wpm=20, freq=700))
```

```text
... --- ...
SOS
HELLO WORLD
```

## Rules

- A space separates letters. ` / ` separates words.
- The output is upper case. Characters that have no code in `morse.MORSE_CODE` are dropped.
- A dot lasts `1200 / wpm` milliseconds. A dash is 3 dots. The gap in a letter is 1 dot, between letters 3, and between words 7.
- Decode with the same `wpm` and `freq` as the encoder.

---
[← DTMF reference](dtmf-reference.md) · [Home](index.md) · [FSK modem →](fsk.md)
