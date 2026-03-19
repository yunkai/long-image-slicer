# 🖼️ Long Image Slicer - 长截图智能切片

将超长图片（聊天记录、长截图）按 9:16 比例智能切片，确保文字/拼音不被分割，输出 PDF/ZIP/切片图片。

[![ClawHub](https://img.shields.io/badge/ClawHub-long--image--slicer-blue)](https://clawhub.ai/skills/long-image-slicer)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

---

## ✨ 功能特点

- 🎯 **智能切片** - 自动分析图片内容密度，确保文字/拼音不被截断
- 📄 **A4 PDF 导出** - 生成标准 A4 尺寸 PDF，适合打印
- 📦 **ZIP 打包** - 所有切片图片打包下载
- 🔍 **精准定位** - 在文字间隙处切分，保持内容完整性
- ⚙️ **高度可配置** - 支持自定义切片比例和输出路径

---

## 📦 安装

### 方式 1：ClawHub（推荐）

```bash
clawhub install long-image-slicer
```

### 方式 2：手动安装

```bash
git clone https://github.com/yunkai/long-image-slicer.git
cd long-image-slicer
pip3 install Pillow numpy reportlab python-docx
```

---

## 🚀 使用示例

### 基本用法

```bash
# 切片
python3 scripts/slice_processor.py /path/to/source.jpg /path/to/output

# 生成 PDF
python3 scripts/create_pdf.py /path/to/output/slices_v7 /path/to/output.pdf
```

### 在 OpenClaw 中使用

发送长截图给 OpenClaw 助手，说：
> "这张长截图帮我切片，文字不要截断"

助手会自动处理并返回：
- 切片图片目录
- A4 PDF 文档

---

## 📁 输出文件

| 文件/目录 | 说明 |
|-----------|------|
| `slices_v7/` | 切片图片目录（slice_01.jpg ~ slice_N.jpg） |
| `slices_v7.pdf` | A4 PDF 文档（带页码） |
| `slices_v7.zip` | 所有切片打包的 ZIP 文件 |

---

## ⚙️ 配置说明

### 切片参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| 目标宽度 | 781px | 切片宽度 |
| 宽高比 | 16:9 | 切片比例 |
| 目标高度 | ~1388px | 根据宽高比计算 |
| 高度容差 | ±15% | 允许的高度偏差 |

### PDF 参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| 纸张大小 | A4 | 21.0cm × 29.7cm |
| 上边距 | 1cm | 页面顶部边距 |
| 下边距 | 1cm | 页面底部边距 |
| 左右边距 | 自动 | 根据图片宽度计算（相等） |
| 页码位置 | 右下角 | 距右 1cm，距底 0.5cm |

---

## 🔧 依赖

```bash
pip3 install Pillow numpy reportlab python-docx
```

或：

```bash
pip3 install -r requirements.txt
```

---

## 📝 版本历史

### v1.0.1 (2026-03-19)
- 🔒 修复安全问题：移除硬编码绝对路径
- ✅ 改用命令行参数和相对路径
- 📦 提高可移植性

### v1.0.0 (2026-03-15)
- 🎉 初始发布
- 🧠 智能切片算法 v7
- 📄 PDF 生成器 v5
- 📦 ZIP 打包功能

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

---

## 📄 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

---

## 🙏 致谢

- 感谢使用 Long Image Slicer！
- 如有问题或建议，欢迎联系作者。

---

**作者：** 果光 (@yunkai)  
**项目主页：** https://github.com/yunkai/long-image-slicer
