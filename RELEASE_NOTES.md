# v3.0.1 · STUDIO 版

## 修复

- 修复部分电脑启动时弹出: `未能从程序集 UIAutomationTypes 中加载类型 IRawElementProviderSimple`
  - 主窗口禁用 UI 自动化 Peer，避免触发该加载
  - 全局异常处理对 UIAutomation 相关非致命异常静默处理（仅记录 crash.txt，不再弹窗）
- 修复 PMCA_ROOT 指向（部分脚本连接失败）
- 补全包内 luts/ 预置目录（12 款预置滤镜）

## 功能

- 主操作：检测相机 / 一键注入（9 插件）/ 安装运行依赖
- 导入到相机：自定义 LUT / 快门音效 / 12 款预置滤镜
- 工具：日志 / USB 诊断 / 清理缓存 / 修复驱动
- LUT 列表最多 20 项
- 便携版自带 Python 3.11.9，解压即用

## 下载

见下方 Assets 中的 `A7M3-Toolbox-STUDIO-v3.0.1.zip`。