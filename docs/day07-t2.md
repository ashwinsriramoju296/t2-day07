from pathlib import Path
from PIL import Image

ROOT = Path(__file__).resolve().parent.parent
OUT = ROOT / 'images'

POSTS = {
    'a': {'accent': (45, 212, 191)},
    'b': {'accent': (56, 189, 248)},
    'c': {'accent': (167, 139, 250)},
}

for key, spec in POSTS.items():
    for tag, size in [('ig', (1080, 1350)), ('li', (1200, 627))]:
        im = Image.new('RGB', size, spec['accent'])
        img = im.convert('RGB').quantize(colors=2, method=Image.MEDIANCUT, dither=Image.NONE)
        img.save(OUT / f'post_{key}_{tag}.png', 'PNG', optimize=True, compress_level=9)
        print('wrote', key, tag)
