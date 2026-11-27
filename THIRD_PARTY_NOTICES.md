# 第三方许可声明

Bifold 以 GNU GPL 第 3 版或更高版本发布（见 `LICENSE.txt`）。编译出来的 App 包含下列组件。每个组件的许可证全文在 `App/Licenses/texts/`，App 内在「设置 › 关于 Bifold › 开源许可」。

预置的 6 款自制游戏单独列在 `App/Bundled/catalog.json` 和 `App/Bundled/licenses/`。

| 组件 | 许可证 | 用途 | 源代码 | 全文 |
|---|---|---|---|---|
| Bifold | GPL-3.0-or-later | 本 App。以 GNU GPL 第 3 版（或更高版本）发布，任何人都可以取得、修改和再发布源代码 | <https://github.com/Bifold-Emu/Bifold> | `App/Licenses/texts/GPL-3.0.txt` |
| Azahar | GPL-3.0-or-later（部分文件 GPL-2.0-or-later） | 模拟核心，Citra 的后继项目 | <https://github.com/azahar-emu/azahar> | `App/Licenses/texts/GPL-3.0.txt` |
| MoltenVK | Apache-2.0 | Vulkan → Metal | <https://github.com/KhronosGroup/MoltenVK> | `App/Licenses/texts/MoltenVK.txt` |
| SPIRV-Cross（MoltenVK 内） | Apache-2.0 | 着色器转换 | <https://github.com/KhronosGroup/SPIRV-Cross> | `App/Licenses/texts/SPIRV-Cross.txt` |
| cereal（MoltenVK 内） | BSD-3-Clause | 序列化 | <https://github.com/USCiLab/cereal> | `App/Licenses/texts/cereal.txt` |
| dynarmic | 0BSD | ARM 动态重编译（JIT） | <https://github.com/azahar-emu/dynarmic> | `App/Licenses/texts/dynarmic.txt` |
| oaknut | MIT | ARM64 代码生成 | <https://github.com/merryhime/oaknut> | `App/Licenses/texts/oaknut.txt` |
| mcl | MIT | dynarmic 的工具库 | <https://github.com/azahar-emu/mcl> | `App/Licenses/texts/mcl.txt` |
| robin-map | MIT | 哈希表 | <https://github.com/Tessil/robin-map> | `App/Licenses/texts/robin-map.txt` |
| Boost | BSL-1.0 | 通用 C++ 库 | <https://www.boost.org> | `App/Licenses/texts/Boost.txt` |
| Crypto++ | BSL-1.0 | 加解密 | <https://github.com/cryptopp-modern/cryptopp-modern> | `App/Licenses/texts/CryptoPP.txt` |
| LibreSSL | OpenSSL / SSLeay / ISC | 网络加密 | <https://www.libressl.org> | `App/Licenses/texts/LibreSSL.txt` |
| fmt | MIT | 文本格式化 | <https://github.com/fmtlib/fmt> | `App/Licenses/texts/fmt.txt` |
| ENet | MIT | 联机网络 | <https://github.com/lsalzman/enet> | `App/Licenses/texts/ENet.txt` |
| cpp-httplib | MIT | HTTP | <https://github.com/yhirose/cpp-httplib> | `App/Licenses/texts/cpp-httplib.txt` |
| cpp-jwt | MIT | 联机大厅认证 | <https://github.com/arun11299/cpp-jwt> | `App/Licenses/texts/cpp-jwt.txt` |
| JSON for Modern C++ | MIT | JSON | <https://github.com/nlohmann/json> | `App/Licenses/texts/nlohmann-json.txt` |
| inih | BSD-3-Clause | 配置文件 | <https://github.com/benhoyt/inih> | `App/Licenses/texts/inih.txt` |
| teakra | MIT | DSP 模拟 | <https://github.com/wwylele/teakra> | `App/Licenses/texts/teakra.txt` |
| SoundTouch | LGPL-2.1 | 音频拉伸 | <https://codeberg.org/soundtouch/soundtouch> | `App/Licenses/texts/SoundTouch.txt` |
| OpenAL Soft | LGPL-2.0-or-later | 音频输出 | <https://github.com/kcat/openal-soft> | `App/Licenses/texts/OpenAL-Soft.txt` |
| FAAD2 | GPL-2.0-or-later | AAC 解码 | <https://github.com/knik0/faad2> | `App/Licenses/texts/FAAD2.txt` |
| FFmpeg（仅头文件） | LGPL-2.1-or-later | 录像接口的头文件 | <https://ffmpeg.org> | `App/Licenses/texts/FFmpeg-headers.txt` |
| Zstandard | BSD-3-Clause | 即时存档压缩 | <https://github.com/facebook/zstd> | `App/Licenses/texts/Zstandard.txt` |
| xxHash | BSD-2-Clause | 哈希 | <https://github.com/Cyan4973/xxHash> | `App/Licenses/texts/xxHash.txt` |
| LodePNG | Zlib | PNG | <https://github.com/lvandeve/lodepng> | `App/Licenses/texts/LodePNG.txt` |
| dds-ktx | BSD-2-Clause | 纹理格式 | <https://github.com/septag/dds-ktx> | `App/Licenses/texts/dds-ktx.txt` |
| nihstro | BSD-3-Clause | 着色器工具 | <https://github.com/neobrain/nihstro> | `App/Licenses/texts/nihstro.txt` |
| glslang | BSD-3-Clause 等 | 着色器编译 | <https://github.com/KhronosGroup/glslang> | `App/Licenses/texts/glslang.txt` |
| SPIRV-Tools | Apache-2.0 | 着色器工具 | <https://github.com/KhronosGroup/SPIRV-Tools> | `App/Licenses/texts/SPIRV-Tools.txt` |
| SPIRV-Headers | MIT（Khronos） | 着色器头文件 | <https://github.com/KhronosGroup/SPIRV-Headers> | `App/Licenses/texts/SPIRV-Headers.txt` |
| sirit | BSD-3-Clause | SPIR-V 生成 | <https://github.com/azahar-emu/sirit> | `App/Licenses/texts/sirit.txt` |
| Vulkan-Headers | Apache-2.0 或 MIT | Vulkan 头文件 | <https://github.com/KhronosGroup/Vulkan-Headers> | `App/Licenses/texts/Vulkan-Headers.txt` |
| Vulkan Memory Allocator | MIT | 显存管理 | <https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator> | `App/Licenses/texts/VulkanMemoryAllocator.txt` |
| 替代系统数据（字体、Mii 等） | GPL-2.0；字体含 OFL-1.1 与 GPL-2.0-or-later | 没有导入主机系统文件时使用 | <https://github.com/B3n30/citra_system_archives> | `App/Licenses/texts/system-archives.txt` |
| Montserrat | OFL-1.1 | 替代系统字体 | <https://github.com/JulietaUla/Montserrat> | `App/Licenses/texts/Montserrat.txt` |

Azahar 及其子模块的版本由 `scripts/bootstrap.sh` 固定（当前 Azahar 2126.2）；本项目对它们的改动在 `patches/`。
