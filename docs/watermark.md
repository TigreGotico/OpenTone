# Watermarking
<!-- agent-hint
covers: how to hide bytes in audio and read them back
source: opentone/watermark/__init__.py
generated: no
verify: python3 -c "import re,subprocess,sys,tempfile;p=re.findall(r'\x60{3}python\n(.*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/watermark.md').read(),re.S);d=tempfile.mkdtemp();sys.exit(not p or any(subprocess.run([sys.executable,'-c',c],cwd=d,capture_output=True,text=True).stdout!=o for c,o in p))"
see: api-reference.md
-->

`opentone.watermark` hides bytes in an existing audio file with a spread-spectrum mark. The extractor does not need the original file. Install `"opentone[all]"`.

```python
import numpy as np
from opentone import watermark
from opentone._audio import write_wav

t = np.arange(8000 * 6) / 8000
write_wav((6000 * np.sin(2 * np.pi * 220 * t)).astype(int).tolist(), "song.wav")
watermark.embed("song.wav", "marked.wav", b"owner-id", key=12345)
print(watermark.extract("marked.wav", 8, key=12345))
```

```text
b'owner-id'
```

- The host is cut into one segment for each payload bit. A segment needs at least 16 samples, or `embed` raises `WatermarkError`.
- `extract` needs the payload length in bytes and the same `key`.
- `alpha` (default 0.05) is the mark amplitude as a part of the host's standard deviation, about 26 dB below it.
- Extraction depends on the host audio. It suppresses low-frequency content. With a broadband host, such as white noise, it can return wrong bytes. Check `extract` after `embed`.
- The mark survives mild noise. It is not a cryptographic mark.

---
[← Spectrogram art](spectrogram.md) · [Home](index.md) · [API reference →](api-reference.md)
