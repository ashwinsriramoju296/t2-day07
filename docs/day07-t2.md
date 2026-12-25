# Day 07 Task T2 Record

I built three social posts for a Gulf/EU buyer audience, each published on LinkedIn and Instagram, with code-generated images committed to a public GitHub repo.

Themes: A, a forward deployed engineer sits with the client before writing code. B, a 5G and open RAN deployment review surfaces what a vendor deck hides. C, judge a computer vision pilot in thirty days with one measurable number.

Each post has a hook line, 90 to 160 plain words, short lines, no em dashes, and five hashtags for LinkedIn and Instagram captions.

Images are generated with Python Pillow at 1080 by 1350 for Instagram and 1200 by 627 for LinkedIn, quantized to two colors and committed as real binary PNGs to ashwinsriramoju296/t2-day07. Raw URLs serve the images to Instagram.

All six posts are published. LinkedIn shares: A 7542280921652154368, B 7542280943202635777, C 7542280968326447104. Instagram media: A 18137524786750385, B 17919530496286356, C 18142547068640510.

Lessons: keep base64 payloads under one thousand characters per commit call; use real binary PNGs not text-encoded ones; use raw hashtags not percent-encoded ones in captions. The repo holds only the six final images, six captions, and the generator script.