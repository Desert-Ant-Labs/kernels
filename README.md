# Ant Kernels

Precompiled, SHA-256-verified binary releases for the [Desert Ant Labs](https://desertant.com) runtime.

You do not need to clone or build this repository. Add the public SDK from [Desert-Ant-Labs/desert-ant-core](https://github.com/Desert-Ant-Labs/desert-ant-core) and your build tool downloads and verifies the matching release automatically.

## Start here

- **SDK and source wrappers:** [Desert-Ant-Labs/desert-ant-core](https://github.com/Desert-Ant-Labs/desert-ant-core)
- **CLI:** [Desert-Ant-Labs/desert-ant-cli](https://github.com/Desert-Ant-Labs/desert-ant-cli)
- **Documentation:** [desertant.com/docs](https://desertant.com/docs)
- **Models:** [desertant.com/models](https://desertant.com/models) and [huggingface.co/desert-ant-labs](https://huggingface.co/desert-ant-labs)
- **Releases and checksums:** [GitHub Releases](https://github.com/Desert-Ant-Labs/kernels/releases)

## Release assets

Precompiled artifacts are attached to each GitHub Release alongside `checksums.sha256` and are not checked into git:

- **Apple platforms:** `AntKernels.xcframework.zip` (macOS, iOS, and iOS Simulator slices with precompiled Metal libraries)
- **Linux and Windows:** static kernel libraries and public C ABI headers
- **NVIDIA GPUs:** precompiled `libantcuda.so` and `antcuda_llm.dll`

## License

All release assets are licensed under the Desert Ant Labs Source-Available License. See [LICENSE.md](LICENSE.md) and [https://license.desertant.com](https://license.desertant.com) for the current terms.
