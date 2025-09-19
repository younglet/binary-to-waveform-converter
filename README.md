# 二进制到方波信号转换器

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

一个简单的Web应用程序，用于将用户输入的二进制数字序列转换成对应的方波信号图，并提供保存功能。

## 功能特性

- **实时预览**：在用户输入二进制数字时即时生成并显示相应的方波信号图。
- **错误提示**：当输入不合法（非0或1字符）时，会给出明确的错误提示信息。
- **保存图片**：允许用户下载当前显示的方波信号图为PNG格式的图片。

## 使用方法

1. 打开应用页面后，在输入框中输入0和1组成的二进制字符串。
2. 输入过程中，下方画布将自动更新以展示对应的方波信号图形。
3. 如果需要保存当前的波形图，点击“保存波形图”按钮即可下载。

## 技术栈

- HTML5
- CSS3（包括Flexbox布局与响应式设计）
- JavaScript（Canvas API）

## 运行项目

只需将项目克隆到本地服务器目录下并通过浏览器访问`index.html`文件即可运行本项目。

```bash
git clone https://github.com/younglet/binary-to-waveform-converter.git
```
然后打开binary-to-waveform-converter/index.html