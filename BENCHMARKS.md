# Preliminary baseline (user reported; unverified)
TOTK menu: app 3.13 GB, Metal 1.52 GB, 29.98 FPS, GPU 11.59 ms. Open world: app 4.61 GB, Metal 1.69 GB, 29.98 FPS, GPU 30.80 ms, interval 33.35 ms; spatial upscale 1920x1080 to 2731x1536. ~12k shaders, ~20k pipelines. No observed microstutter.
Problem Zelda (identity TBD): app 6.01–6.10 GB, Metal 2.46–2.97 GB, 18–30 FPS, 61242 shaders. Reported Jetsam vm-pageshortage, 431130 pages x 16 KiB = 6.58 GiB; original log pending.
Protocol: fixed scene/settings, cold and warm cache separately, three runs, change one variable, record peak footprint, thermal state, frame times, crashes, startup duration. Targets are hypotheses, not results.
