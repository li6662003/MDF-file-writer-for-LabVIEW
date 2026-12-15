# MDF File Writer for LabVIEW

MDF File Writer for LabVIEW provides VIs for writing measurement data to
ASAM MDF 4 (.mf4) files from LabVIEW. It is intended for test and
measurement applications that need to exchange recorded data with
MDF-compatible analysis tools.

## 中文简介

本库提供可在 LabVIEW 中调用的 VI，用于组织测量数据组和通道并写出 MF4 文件。可先用模拟数据验证保存流程，再用独立读取器检查数据与时间戳，不需要采集硬件。

## Library

| Area | VIs |
| --- | --- |
| File lifecycle | MdfInit.vi, MdfStart.vi, MdfSave.vi, MdfClose.vi |
| File metadata | MdfSetHead.vi |
| Data groups and channels | MdfCreateDataGroup.vi, MdfCreateChannel.vi |
| Values and helpers | MdfSetChannelValue.vi, getMdfType.vi, ns1970.vi |

Open MdfFile.lvlib to inspect the interface. The table lists files, not
a guaranteed call sequence for every configuration.

## Setup and first check

1. Use a Windows and LabVIEW setup that can open the VIs. Confirm matching
   architecture and verify any required runtime and DLL dependencies.
2. The repository includes `mdflibrary.dll`, but its exact upstream build and runtime requirements are not documented here. Verify its provenance, version, architecture and dependencies before loading it.
3. Inspect the library's connectors. Configure an output in a writable
   temporary folder, define a group and channels, write synthetic data,
   and save and close the file.
4. Reopen the result with an independent MDF reader. Verify channel names,
   units, values, sample counts, sample intervals and the absolute start time.

## Compatibility and timing

The public repository does not currently include a verified compatibility
matrix. Report the exact Windows, LabVIEW, DLL and reader versions when
sharing a result. Verify the file-header start time separately from
relative sample times; also note the reader's display time zone.

## License

See [LICENSE](LICENSE) for the project code's MIT license. The DLL and its dependencies
must have their provenance and applicable license terms documented separately.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for issue reports and the testing checklist.

## 支持作者

如果你喜欢作者可以打赏。
<img width="821" height="963" alt="image" src="https://github.com/user-attachments/assets/4892d3f6-00cf-42eb-bdd3-7159c9d0230f" />
