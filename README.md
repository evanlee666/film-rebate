# 银室 · Silverroom（原片边 Film Rebate）

银室是一款面向胶片摄影与数码摄影的 Windows 本地数字暗房。由原片边胶片边框编辑器发展而来，集真实底片反相、RAW 调色、数码仿胶片、135/120 边框、拍立得相纸和批量导出于一体。

## 最新版本 v3.5.2

适用于 Intel 或 AMD 64 位 Windows 电脑。

- [Windows x64 安装包（含 MCP）](https://github.com/evanlee666/film-rebate/releases/download/v3.5.2/Silverroom-3.5.2-Windows-x64-MCP.msi)（80.64 MiB）
- [Windows x64 原生便携 ZIP（含 MCP）](https://github.com/evanlee666/film-rebate/releases/download/v3.5.2/Silverroom-v3.5.2-Windows-x64.zip)（80.59 MiB）
- [PakePlus ZIP](https://github.com/evanlee666/film-rebate/releases/download/v3.5.2/Silverroom-v3.5.2-PakePlus.zip)（80.26 MiB，不含原生 MCP 和原生更新助手）
- [SHA-256 校验清单](https://github.com/evanlee666/film-rebate/releases/download/v3.5.2/SHA256SUMS.txt)
- [静态签名更新清单](https://github.com/evanlee666/film-rebate/releases/latest/download/update.json)
- [银室 v3.5.2 正式发布页](https://github.com/evanlee666/film-rebate/releases/tag/v3.5.2)

> **旧版本升级提示（v3.4.6 及更早的 Windows 原生版）**：如果程序提示 GitHub API 403/429、找不到安装按钮，或点击更新后无法继续，请从上方下载 v3.5.2 完整安装包或原生便携 ZIP。原版 v3.4.1 存在更新锁未释放的缺陷，且可能遇到 API 限流；重新安装同一旧版本无法解决。先保存项目并退出旧版，安装新版或解压至独立普通软件目录，再打开新版确认项目恢复；请勿清除原照片或应用数据。完成这一次手动升级后，可使用 v3.5.2 的静态签名更新机制。

### v3.5.2 更新内容

- 修复更新锁未释放导致下载安装请求被忽略的问题。
- 新增更新确认、检查和保存超时反馈、失败重试；静态签名清单与备用镜像优先，保留完整性和签名验证。
- 原版 v3.4.1 用户若更新卡住，须使用本页完整包手动迁移一次；请先备份项目和原照片，不必先卸载旧版。

### v3.5.1 更新内容

- Windows 原生更新器优先使用静态签名清单，正常更新不依赖 GitHub Releases REST API。
- 签名校验、SHA-256 校验、安装前项目保存及失败回滚。
- 修复窗口标题版本号，统一为 v3.5.1；保留 v3.5.0 GPU 渲染功能。

### v3.5.0 更新内容

- 重构 WebGL2 GPU 渲染，优化 RAW 导入、负片翻正、切图、蒙版和调色响应。
- 后台 GPU 分块导出，保留 16 位 TIFF 精度，遇到 GPU 错误时安全回退 CPU。
- 修复在线更新确认、进度反馈及 GitHub API 限流后的校验清单回退机制。
- 若旧版自身的更新器无法开始下载，请首次手动安装或解压 v3.5.0，再使用新版更新器。升级前建议备份项目。

### Windows x64 MCP 版

安装包已集成 MCP，无需单独下载。

1. 安装 MCP 版，双击桌面的 **Silverroom (MCP)** 图标即可编辑照片。
2. 如需接入 Codex，把下面的配置加入 `config.toml`，并将用户名或安装目录替换为实际路径。
3. 重启 Codex，在银室窗口授权要处理的图片。首次连接可以调用 `status` 查询授权状态。需要导出时，在银室选择本地目录。

```toml
[mcp_servers.silverroom]
command = 'C:\Users\你的用户名\AppData\Local\Silverroom\银室 · Silverroom.exe'
args = ["--mcp"]
startup_timeout_sec = 45
```

### v3.3.2 更新内容

- 优化真实彩色负片反相与橙色色罩校正，加入有效画面识别和片基连续性检测。
- 改进高位深 RAW 线性解码，减少通道截断造成的偏色。
- 支持标准 C-41、富士 C-41、ECN-2 电影负片及已中和白平衡的乳剂校正选项。
- 新增点选灰点校准与阴影、中间调、高光独立色彩平衡。
- 支持整卷冲印校准同步及仅调色照片的 16 位 TIFF 导出。旧工程可重新执行自动反相应用新版算法。

### 数字暗房

- **真实胶片** — 彩色负片、黑白负片、正片或已反相扫描，提供自动反相、手动片基取样、胶卷档案和局部取样修复。
- **数码仿胶片** — 32 款近似胶片色调，涵盖彩色负片、反转片、电影负片和黑白片，支持强度、相纸、颗粒与 Halation 光晕调节。
- **非破坏性编辑** — 基础调色、曲线、蒙版画笔与渐变、锐化降噪、镜头校正、预设与原图对比。

胶片模拟为近似效果，真实反相成片仍可根据原片曝光及扫描条件手动校正。软件演示视频为早期片边版本。

## 历史版本 · 片边 v2.0.1

适用于使用 Intel 或 AMD 64 位处理器的 Windows 电脑。

- [GitHub 直链 · Windows X64 安装包（v2.0.1）](https://github.com/evanlee666/PakePlus/releases/download/eddadeefebe/eddadeefebe_2.0.1_x64-setup.exe)
- [百度网盘备用下载 · Windows X64 安装包（v2.0.1）](https://pan.baidu.com/s/1zrxmhs1h4omqWBDPqktCDw?pwd=578s)，提取码 `578s`
- [查看 v2.0.1 发布页和其他平台安装包](https://github.com/evanlee666/PakePlus/releases/tag/eddadeefebe)


两个入口提供同一份安装包。如果 GitHub 下载较慢或中途断开，可改用百度网盘。校验值（SHA-256）

`3b11c9687872619a83d5423ca0b465fcf12c9b1cc009cf5b8d85b632671e8609`

旧版 Windows 便携 ZIP 可在[片边 v1.0.2 发布页](https://github.com/evanlee666/film-rebate/releases/tag/v1.0.2)下载。

## 软件演示

https://github.com/user-attachments/assets/b3161851-a0bc-46b3-9d60-da6c2afff89f

## 主要功能

| 功能 | 可以做什么 |
| --- | --- |
| 胶片边框 | 支持 135 全格、半格、XPan，以及 120 的 645、6×6、6×7 和 6×9。可搜索 Kodak、Fujifilm、乐凯、电影卷等胶卷，也可以自定义边印文字、颜色和光晕。 |
| 扫描效果 | 可调片孔底色、漏光强度和方向、胶片过期程度、边框圆角。日期印记可选样式并调整颜色和大小。 |
| 拍立得相纸 | 支持 Polaroid 和 instax 等相纸规格。可以换底色、图案或导入自己的边框图片。支持正反面并排和分别添加文字。 |
| 文字与多重曝光 | 可用内置中英文字体，直接拖动、旋转和拉伸文字。画笔可以从照片画到边框。每张照片可叠加最多 8 张图，逐层调节混合方式、强度、位置、角度和缩放。 |
| 拼图 | 最多放 40 张照片。多行胶片可选胶卷、起始帧号和行距。拍立得叠放可分别移动相纸和框内照片，也可设置背景比例、纯色或模糊照片背景。 |
| 批量处理 | 照片条支持多选、逐张修改和批量套用设置。导出可选当前、勾选或全部照片，多张可打包成 ZIP，也可暂停后继续。 |

## 快速上手

1. 启动「银室」，在主页点 **打开图片**，一次可导入多张照片。进入数字暗房选择数码仿胶片或真实胶片，也可进入边框编辑。
2. 在照片条点击要编辑的照片，在右侧选择 **135、120 或拍立得**。双击预览里的框内照片，出现虚线后就可以拖动位置。点照片外退出调整。
3. 点击 **原图对比**，用左右并排或拖动分界线查看效果。要做多张拼图，点顶部的 **拼图**。
4. 点 **导出图片**，选择范围、文件格式和保存位置。软件会记住上次选择的导出格式。

## 文件格式与快捷键

- **导入**：支持 JPG、PNG、BMP、TIFF 和多种相机 RAW。RAW 能否读取取决于相机型号与文件编码。
- **导出**：支持 JPG、PNG、TIFF、BMP 和线性 DNG。导出的 DNG 保存的是已经渲染的成片。
- **Ctrl+A**：在照片条全选，再按一次取消全选。
- **Ctrl+Z** 撤回，**Ctrl+Y** 或 **Ctrl+Shift+Z** 重做。选中预览里的文字后，按 **Delete** 删除该段文字。

## 项目与隐私

照片在本机处理。主页的 **最近使用项** 可以恢复照片条、单张编辑设置和撤回历史。右键可移除单条列表记录，也可清空整个列表，这些操作不会删除电脑里的原图。自定义预设及常用保存路径会保留，拼图草稿在退出后清空。
