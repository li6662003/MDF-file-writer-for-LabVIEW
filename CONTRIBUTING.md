# Contributing

Open a GitHub issue for a reproducible defect or compatibility report.
For a pull request, list the modified VIs, the LabVIEW save version, the
dependency version and which checks passed or were not run.

Include the repository commit, Windows version, LabVIEW version and
bitness, DLL version and architecture, reader and reader version,
smallest reproducible steps, expected result and exact error.

Use synthetic data when attaching examples. Do not attach customer
measurement files, logs, credentials or binaries without confirmed
redistribution rights.

## Compatibility test record

| Check | Expected | Result |
| --- | --- | --- |
| Open library and resolve DLL | No dependency errors | Not tested |
| Write, save and close | Output exists and opens in independent reader | Not tested |
| Channel values | Two channels, 10 expected values on each | Not tested |
| Relative time | 0.000–0.090 s in 0.010 s steps | Not tested |
| Absolute start | Matches the specified UTC start after accounting for viewer time zone | Not tested |

Record the exact versions, UTC input time, commit and test date next to
the results. Treat unsupported or untested environments as unverified.
