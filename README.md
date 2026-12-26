# 星键 · 曲目导入

在 AstroBox 中选择一首 MP3、WAV 或 FLAC，插件会在本机生成四轨谱面和 Opus 音频，再通过蓝牙发送到手环上的《星键》。

**[下载插件 1.1.0](https://raw.githubusercontent.com/SXM081115/StarKeys_AstroBoxPlugin-release/refs/heads/main/dist/StarKeys-Import.abp)**　·　[文件校验值](SHA256SUMS)　·　[插件清单](dist/manifest.json)

## 导入曲目

需要支持 API Level 3 和 WASI 2 的 AstroBox。手环端需安装支持曲目导入的《星键》（配套版本 0.11.0）及对应的 Kern 模块。插件包仅包含导入工具。

1. 在 AstroBox 中安装插件，只连接要接收曲目的手环。
2. 在手环上打开《星键》，停留在首页。
3. 在插件中点「选择音频并发送」，选择一首不超过 32 MB、时长不超过 10 分钟的音频。传输期间保持蓝牙连接和游戏首页打开。
4. 等插件提示「已保存到星键」后，点游戏首页的曲名，在选曲页找到新曲目。需要释放空间时，可在「管理曲库」中删除导入的曲目。

同一份录音重复导入只保留一首。手环最多保存 30 首导入曲目，实际容量取决于剩余空间和谱面大小。

## 数据与权限

插件在内存中处理所选文件，不上传音频，也不在插件目录保存副本。手环端将转码后的录音和谱面保存在《星键》的私有目录。

| 权限 | 用途 |
| --- | --- |
| `device` | 确认当前只连接了一台目标设备 |
| `interconnect` | 向《星键》发送谱面和音频分片 |
| `register_interconnect_recv` | 接收分片回执和保存结果 |
| `timer` | 等待回执超时后重试 |

[Opus 许可声明](dist/OPUS-LICENSE.txt)
