This page contains usage information for `pytom_merge_stars.py`.

Basic usage of the script is:
```
pytom_merge_star.py [-h] [-i INPUT_DIR] [-o OUTPUT_FILE] [--log LOG]
```

, the script will try to merge all the starfiles in the current working directory and save them to a new file `particles.star`.

Merge multiple star files in the same directory. -- Marten Chaillet (@McHaillet)

```
options:
  -h, --help            show this help message and exit
  -i INPUT_DIR, --input-dir INPUT_DIR
                        Directory with star files, script will try to merge all files that end in '.star'.
  -o OUTPUT_FILE, --output-file OUTPUT_FILE
                        Output star file name.
  --log LOG             Can be set to `info` or `debug`
```