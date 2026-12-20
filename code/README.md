# Conversion code

`spikeglx_to_bids.py` converts SpikeGLX Neuropixels `.meta`/`.bin` recordings to BIDS-iEEG. It writes BrainVision headers and markers, BIDS sidecars, channel tables, probe-local electrode coordinates, participant files, and a conversion report. Signal binaries are hardlinked without rewriting.

## Usage

```sh
python code/spikeglx_to_bids.py \
  --source <PATH_TO_DATA>/source_recordings \
  --output <PATH_TO_DATA>/bids
```

Use `--smoke` to convert only the NP03 subject. The source directory must contain the SpikeGLX `.meta` files and their corresponding `.bin` files. The output directory is the BIDS dataset root.

The script uses Python's standard library plus NumPy. It coarsens metadata timestamps to the dataset's year-level convention and removes source-only path and original-timestamp fields from copied metadata.
