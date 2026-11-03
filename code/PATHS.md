# Absolute paths in `code/` (close-out, 3 Nov 2026)

The conversion scripts were run on Voyager (SDSC) inside Kubernetes Jobs and keep the paths of that environment. They are listed here instead of being edited, so the scripts stay exactly as run. To re-run a script, replace each path with the location named in the last column.

| file | line | path as written | what it is / what to use |
|---|---|---|---|
| `code/g10_np7_convert.py` | 10 | `/voyager/ceph/groups/sdp190/bpinto/ieeg-nemar-20261005` | campaign root on Voyager (`$R`/`W`); replace with your own working directory |
| `code/g10_np7_convert.py` | 11 | `/work/open500/src-literature-7/files` | scratch directory inside the Kubernetes Job (emptyDir); any temporary directory works |
| `code/g10_np7_convert.py` | 12 | `/work/src-literature-7/bids` | scratch directory inside the Kubernetes Job (emptyDir); any temporary directory works |
| `code/g10_np7_convert.py` | 15 | `/work/src-literature-7/bids_smoke` | scratch directory inside the Kubernetes Job (emptyDir); any temporary directory works |
| `code/g10_np7_convert.py` | 189 | `/work/src-literature-7/convert_report.json` | scratch directory inside the Kubernetes Job (emptyDir); any temporary directory works |
| `code/g10_np7_convert.py` | 189 | `/work/src-literature-7/convert_report_smoke.json` | scratch directory inside the Kubernetes Job (emptyDir); any temporary directory works |
