## Usage

See `python3 -m horus_media_examples.example_strategy --help` for extended option list

## Samples
```
python3 -m horus_media_examples.example_strategy 4.478738,51.922983,44.19  -r 21 --path=C:\Users\my_user\output\ --clipping 15 200 --db-password=horusweb

python3 -m horus_media_examples.example_strategy 4.478738,51.922983,44.19 "(4.486649, 51.895750, 47.28)" --clipping 15 200

python3 -m horus_media_examples.example_strategy 4.478738,51.922983,44.19  --db-password=horusweb --db-host=192.168.99.100

python3 -m horus_media_examples.example_strategy 4.478738,51.922983,44.19  --clipping 15 200 --mode spherical --size 512 2048

python3 -m horus_media_examples.example_strategy 4.478738,51.922983,44.19  --mode orthographic --size 4096 2048 --geom-width 6 --geom-height 2 --geom-dist 4 --geom-shift 0
```