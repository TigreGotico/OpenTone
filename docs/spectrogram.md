# Spectrogram art
<!-- agent-hint
covers: how to paint an image into an audio spectrogram
source: opentone/spectrogram/__init__.py
generated: no
verify: python3 -c "import re,subprocess,sys,tempfile;p=re.findall(r'\x60{3}python\n(.*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/spectrogram.md').read(),re.S);d=tempfile.mkdtemp();sys.exit(not p or any(subprocess.run([sys.executable,'-c',c],cwd=d,capture_output=True,text=True).stdout!=o for c,o in p))"
see: watermark.md
-->

`opentone.spectrogram` paints an image into the spectrogram of a WAV file. Open the file in a spectrogram viewer to see the picture. Install `"opentone[all]"`.

```python
from PIL import Image
from opentone import spectrogram

Image.new("L", (200, 128), 255).save("logo.png")
spectrogram.encode_image("logo.png", "logo.wav", duration=4.0, f_min=500, f_max=3500)
mag = spectrogram.spectrogram("logo.wav")
print(mag.shape[0])
```

```text
257
```

- Each image column is a time slice and each row a frequency. Brightness sets the amplitude.
- `height` (128) is the number of frequencies, `width` (200) the number of time slices.
- `spectrogram` returns a numpy array with frequency rows from low to high.
- The encoding is one-way: it gives a picture to look at, not the image bytes.

---
[← SSTV](sstv.md) · [Home](index.md) · [Watermarking →](watermark.md)
