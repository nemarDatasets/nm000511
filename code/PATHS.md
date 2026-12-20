# Path configuration

The converter has no embedded machine-specific paths. Provide locations explicitly with command-line flags:

| Flag | Meaning |
|---|---|
| `--source` | Directory containing the source SpikeGLX `.meta` and `.bin` files |
| `--output` | Destination BIDS dataset root |

Example:

```sh
python code/spikeglx_to_bids.py --source <PATH_TO_DATA>/source_recordings --output <PATH_TO_DATA>/bids
```
