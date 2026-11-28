# GitHub 发布资料

以下内容可直接用于新建和完善 GitHub 仓库。

## 仓库基本信息

**建议仓库名**

```text
flowchart-editor
```

**Description / 简介**

```text
无需安装、打开即用的单文件流程图编辑器，支持多种图形、连线、主题、化学式角标、模板保存及 PNG/PDF 导出。
```

**Website**

```text
https://<你的用户名>.github.io/flowchart-editor/
```

**Topics**

```text
flowchart diagram editor html javascript offline-tool github-pages chemistry zero-dependency
```

建议勾选：

- Releases
- Issues（希望接收反馈时开启）
- Preserve this repository（项目稳定后可考虑）

## 首次提交信息

```text
feat: publish flowchart editor v2.1.0
```

## 首个 Release

**Tag**

```text
v2.1.0
```

**Title**

```text
流程图编辑器 v2.1.0
```

**Release notes**

```markdown
## 流程图编辑器 v2.1.0

首个 GitHub 发布版本。

### 主要功能

- 单文件、零依赖，可离线运行
- 流程模块、文本和多种预设图形
- 自定义连线、箭头、主题和背景
- 多选、框选、复制、格式刷、撤销/重做
- 化学式上下标与常用化学名称转换
- 本地自动保存与模板管理
- PNG/PDF 导出和演示模式

### 使用方式

下载 `index.html` 后用现代浏览器打开，或访问仓库的 GitHub Pages 地址。

> 注意：画布和模板默认保存在浏览器本地，清理站点数据前请先导出重要内容。
```

发布 Release 时可把 `index.html` 作为附件上传，方便用户单独下载。

## GitHub Pages

进入 **Settings → Pages**，选择：

```text
Source: Deploy from a branch
Branch: main
Folder: / (root)
```

发布成功后，把 Pages 地址填入仓库右侧的 Website。

## 命令行上传

先在 GitHub 创建一个空仓库，然后在本目录运行：

```powershell
git init
git add .
git commit -m "feat: publish flowchart editor v2.1.0"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

如果使用 GitHub 网页上传，则把本目录中的全部文件拖入仓库即可。

## 仍需本人确认

- 将 README 和本文件中的 `<你的用户名>`、`<仓库名>` 替换为真实值。
- 确认 MIT License 符合你的开源意愿；如果不希望他人自由使用、修改和分发，请在公开上传前更换许可证。
- 根据需要把 `LICENSE` 第一行版权信息中的贡献者名称改为个人名、昵称或组织名。
- 准备一张不含敏感信息的界面截图，用作 README 预览图和 Social preview。

