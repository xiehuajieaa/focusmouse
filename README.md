# 聚焦老鼠

> 轻量化 Windows 桌面鼠标定位高亮工具

双击 Ctrl，全屏半透明遮罩 + 鼠标镂空高亮，帮你瞬间找到光标。

## 功能

- 全屏蒙版遮罩 + 鼠标镂空高亮（圆形/方形/圆角矩形/椭圆）
- 蒙版颜色、透明度、边框、发光特效自由定制
- 入场/出场聚焦动画，三档速度可调
- 定时自动消失 / 常驻显示 / 长按高亮
- 自定义快捷键（双击/组合键/单键）
- 系统托盘常驻，Web 配置面板实时预览
- 多屏适配，配置本地保存，开机自启

## 快速开始

1. 双击 `focusmouse.exe`（托盘常驻）
2. 双击 Ctrl 触发聚焦高亮
3. 右键托盘图标 → 打开配置面板
4. 自定义样式后保存，立即生效

## 系统要求

Windows 10/11（64 位）

## 构建

```bash
# 安装资源工具
go install github.com/akavel/rsrc@latest

# 生成资源文件
rsrc -manifest assets/app.manifest -ico assets/app_icon.ico -o rsrc.syso

# 编译
go build -ldflags="-H windowsgui -s -w" -o exe/focusmouse.exe .
```

## 技术栈

Go 1.26+ · Win32 API · Web 配置面板

## 许可

MIT
