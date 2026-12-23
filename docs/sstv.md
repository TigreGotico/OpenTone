# SSTV
<!-- agent-hint
covers: how to send a grayscale image over audio
source: opentone/sstv/__init__.py
generated: no
verify: python3 -c "import re,subprocess,sys,tempfile;p=re.findall(r'\x60{3}python\n(.*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/sstv.md').read(),re.S);d=tempfile.mkdtemp();sys.exit(not p or any(subprocess.run([sys.executable,'-c',c],cwd=d,capture_output=True,text=True).stdout!=o for c,o in p))"
see: spectrogram.md
-->

`opentone.sstv` sends a grayscale image as frequency-modulated audio, in a slow-scan-TV style. It is not compatible with standard SSTV hardware modes. Install `"opentone[all]"`.

```python
from PIL import Image
from opentone import sstv

Image.new("L", (160, 120), 128).save("photo.png")
sstv.encode_image("photo.png", "photo.wav", width=160, height=120)
img = sstv.decode_image("photo.wav", width=160, height=120)
img.save("recovered.png")
print(img.size, img.mode)
```

```text
(160, 120) L
```

Each line starts with a 1200 Hz sync pulse. Each pixel is a tone from 1500 Hz (black) to 2300 Hz (white). `width`, `height`, `pixel_ms` (default 4) and `sync_ms` (default 5) must be the same at encode and decode. The WAV rate is 16000 Hz.

---
[← Error correction](fec.md) · [Home](index.md) · [Spectrogram art →](spectrogram.md)
