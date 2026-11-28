# 流程图编辑器

一个无需安装、无需构建、打开即用的单文件流程图编辑器。适合制作工艺流程、实验流程、业务流程、化学反应路径和课堂演示图。

English summary: A zero-dependency, single-file flowchart editor that runs directly in a modern browser and can be published with GitHub Pages.

![流程图编辑器界面预览](assets/flowchart-editor-preview.png)

截图展示了流程节点、正交连线、主题颜色、化学式下标和右侧属性编辑面板。

## 在线使用

仓库启用 GitHub Pages 后，访问：

```text
https://<你的用户名>.github.io/<仓库名>/
```

也可以下载 `index.html` 后直接双击打开。项目不需要 Node.js、构建工具或后端服务。

## 功能

- 创建流程模块、文本框和预设图形（菱形、圆形、平行四边形、六边形、起止形、文档形）。
- 拖动、缩放、旋转、调整大小，支持多选、框选、复制、删除和格式刷。
- 在模块之间创建连线，设置颜色、实线/虚线/点线、线宽和单向/双向箭头。
- 支持 10 套主题、网格/纯色/透明背景，以及“适配内容”和演示模式。
- 文本支持加粗、上标、下标和化学式数字自动下标；内置常见化学名称到化学式的转换词典，并可扩展自定义词典。
- 输入反应描述后，可自动生成“原料 → 设备 → 产物”的流程结构（相关输入控件保留在源码中，当前界面默认隐藏）。
- 导出内容区域、选中区域或整个画布为 PNG/PDF。
- 复制选中图形为图片，支持从剪贴板粘贴图片或纯文本。
- 自动保存到浏览器本地存储，支持撤销/重做和模板保存/加载。
- 模板可以嵌入导出的新 HTML 文件，便于把完整工作成果复制到其他电脑继续使用。

## 快速开始

1. 下载或克隆本仓库。
2. 用 Chrome、Edge、Firefox 或其他现代浏览器打开 `index.html`。
3. 点击“添加模块”，输入文字并拖动模块；点击“连线”后依次选择两个模块即可连接。
4. 在右侧属性面板调整颜色、尺寸、字体、形状和旋转角度。
5. 使用顶部 PNG/PDF 按钮导出图像，或使用“保存模板”保存可复用模板。

## 快捷键

| 快捷键 | 操作 |
| --- | --- |
| `N` | 新建模块（在非输入控件中使用） |
| `T` | 添加文本 |
| `L` | 切换连线模式 |
| `F` | 开启或取消格式刷 |
| `Ctrl/Cmd + Z` | 撤销 |
| `Ctrl/Cmd + Y` 或 `Ctrl/Cmd + Shift + Z` | 重做 |
| `Ctrl/Cmd + C` | 复制选中内容为图片 |
| `Ctrl/Cmd + D` | 复制选中模块 |
| `Ctrl/Cmd + A` | 选择全部对象 |
| `Ctrl/Cmd + S` | 手动保存到本机 |
| `Ctrl/Cmd + 0` | 恢复 100% 缩放 |
| `Ctrl/Cmd + +` / `Ctrl/Cmd + -` | 放大 / 缩小画布 |
| `Delete` / `Backspace` | 删除选中对象 |
| `Esc` | 退出演示模式 |
| `?` | 显示或隐藏快捷键面板 |

## 数据与隐私

本工具是纯前端应用，不包含后端接口、统计脚本或远程资源请求。画布状态和模板保存在当前浏览器的 `localStorage` 中：

- 清理浏览器站点数据会删除本机保存的画布和模板。
- 更换浏览器或设备不会自动同步数据。
- 需要跨设备保存时，请使用“导出带模板的新 HTML 文件”，或手动导出 PNG/PDF。
- 粘贴图片时，图片会以内嵌数据的形式写入当前页面状态，较大的图片可能增加浏览器存储占用。

## 浏览器支持

建议使用最新版 Chrome、Edge 或 Firefox。导出、剪贴板写入和本地存储能力受浏览器安全策略影响；直接以 `file://` 打开时，如果剪贴板权限受限，可改用 GitHub Pages 或本地静态服务器访问。

## GitHub Pages 部署

1. 在 GitHub 新建一个公开或私有仓库。
2. 上传本目录内的 `index.html` 及项目资料。
3. 打开仓库的 **Settings → Pages**。
4. 在 **Build and deployment** 中选择 **Deploy from a branch**，分支选择 `main`，目录选择 `/ (root)`。
5. 等待部署完成，打开 GitHub Pages 给出的地址。

本项目没有构建步骤，也不需要配置 Actions。若希望使用自定义域名，可在仓库设置中配置，或添加 GitHub Pages 所需的 `CNAME` 文件。

## 项目结构

```text
flowchart-editor/
├── index.html          # 应用主体：HTML、CSS 和 JavaScript 全部内嵌
├── assets/
│   └── flowchart-editor-preview.png  # GitHub README 界面预览图
├── LICENSE             # MIT 许可证
├── CONTRIBUTING.md     # 贡献说明
├── SECURITY.md         # 安全与隐私说明
├── CHANGELOG.md        # 版本记录
├── GITHUB发布资料.md   # 仓库简介、Topics、Release 和上传命令
└── 发布清单.md         # 上传 GitHub 前的检查清单
```

## 版本说明

当前文件来自“流程图编辑器-2.1.html”，发布目录中的 `index.html` 仅做了文件名整理，没有改动工具逻辑。版本记录见 [CHANGELOG.md](CHANGELOG.md)。

## 许可证

本项目采用 MIT License，详见 [LICENSE](LICENSE)。

