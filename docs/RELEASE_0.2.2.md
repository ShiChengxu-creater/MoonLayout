# MoonLayout 0.2.2

本补丁包含 0.2.1 之后的两项工具链适配。Unicode 表生成器与规范测试用 `0x` 前缀解析十六进制码点，兼容旧版和新版的整数解析接口。MoonBit 1.0 RC3 重新生成了 22 份接口文件，差异只有生成注释。公开函数签名和 Unicode 数据沿用 0.2.1。

验收工具链为 `moon 0.1.20261218`（`6ec65ea`）和 `moonc v1.0.0-rc3+59b6157b9`。本地运行 `python scripts/verify.py` 可复现三个后端的严格检查、构建、测试、24 次示例运行、Unicode 规范测试、ICU/Python 差分和独立 ZIP 消费者验证。

用全新消费者复验 Mooncakes 的确切版本。

```sh
python scripts/verify_published.py --version 0.2.2 --out docs/evidence/registry-0.2.2.json
```

## 发布与复验

MoonLayout 0.2.2 于 2026-12-29 20:22（北京时间）发布。标签 `v0.2.2` 对应发布源码，发布前 CI 已通过。[Mooncakes](https://mooncakes.io/docs/ShiChengxu/moonlayout@0.2.2) · [源码提交](https://github.com/ShiChengxu-creater/MoonLayout/commit/593966bf9a5599a1e4199582667b6fd37d79e46a) · [CI](https://github.com/ShiChengxu-creater/MoonLayout/actions/runs/52518508980)

Mooncakes 上的 ZIP SHA-256 与本地发布包一致。从注册表独立安装后，native、wasm-gc、JS 均通过严格检查、构建和公开 API 测试，每个后端为 1/1。[发布元数据](evidence/release-0.2.2.json) · [注册表复验](evidence/registry-0.2.2.json)
