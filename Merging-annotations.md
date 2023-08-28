This page contains usage information for `pytom_merge_stars.py`.

## Merging starfiles

### Usage

`pytom_merge_stars.py` merges multiple starfiles into a single starfile. Basic usage of the script is, 

```
pytom_merge_star.py [-h] [-i INPUT_DIR] [-o OUTPUT_FILE] [--log LOG]
```

, without providing any parameters the script will try to merge all the starfiles in the current working directory and save them to a new file `particles.star`.

### Parameters

The following options are available:
* `-h, --help` Show a help message and exit
* `-i INPUT_DIR, --input-dir INPUT_DIR` Directory with starfiles, script will try to merge all files that end in '.star'.
* `-o OUTPUT_FILE, --output-file OUTPUT_FILE` Name of the output starfile.
* `--log LOG` Can be set to `info` or `debug` mode.
