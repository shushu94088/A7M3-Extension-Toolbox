# 第三方组件与合规声明（THIRD PARTY NOTICES）

本项目（A7M3 拓展菜单工具箱 · STUDIO 版）为**个人爱好者的免费非商业项目**，
发布包内包含以下第三方组件，按其各自许可证使用：

| 组件 | 位置 | 许可证 | 说明 |
|---|---|---|---|
| Python 3.11.9（便携运行时） | `tools/python/` | PSF License | 随包分发的解释器，完整许可文本见 `tools/python/LICENSE.txt` |
| pyusb | `tools/python/Lib/site-packages/usb/` | BSD-3-Clause | USB 访问库，源码 https://github.com/pyusb/pyusb |
| pycryptodome | `tools/python/Lib/site-packages/Crypto/` | BSD-2-Clause / Public Domain | Sony USB 认证所需加密库，源码 https://github.com/Legrandin/pycryptodome |
| libusb | `tools/python/…/libusb_package/`（DLL） | LGPL-2.1 | USB 驱动层，以动态库方式使用；源码 https://github.com/libusb/libusb |
| Sony-PMCA-RE（ma1co） | `tools/camtool-win/Sony-PMCA-RE-master/` | MIT | Sony 相机 USB (PTP/PMCA) 协议实现；仅用于与相机通信 |
| libwdi / Zadig 驱动文件 | `driver/`（仅 INF/证书数据，不含 exe） | GPL-3.0 / LGPL-3.0 | 用于安装 libusb-win32 驱动；源码 https://github.com/pbatard/libwdi 、 https://github.com/pbatard/zadig |

## 未包含的 Sony 内容（重要）

本发布包**不包含**任何 Sony 固件、官方资源文件（`.uxc`/`.dat`/`.so`）、升级签名密钥、
相机完整备份、分区镜像、校准数据、日志转储或用户个人数据。功能所需的基线数据
（如 LUT 原厂色彩表）由使用者本人的相机在运行时从设备读取，仅在本机使用，不随包分发。

## 用户自行导入的内容

您通过「导入自定义 LUT」「导入快门音效」「导入预置滤镜」导入的素材，
其版权与使用授权由您自行负责；请确保拥有合法使用权。

## 第三方组件源码获取

- Python：https://www.python.org/downloads/source/
- pyusb：https://github.com/pyusb/pyusb
- pycryptodome：https://github.com/Legrandin/pycryptodome
- libusb：https://github.com/libusb/libusb
- Sony-PMCA-RE：https://github.com/ma1co/Sony-PMCA-RE
- libwdi / Zadig：https://github.com/pbatard/libwdi

## robinshie/Sony_A7M3（FL 近似配方）

- 来源：https://github.com/robinshie/Sony_A7M3
- 许可：MIT
- 用途：FL2 / FL3 近似 LUT 配方（`recipes/fl2-reference-srgb.json`、`recipes/leica-film-inspired.json`）。
- 本项目仅使用其公开配方数据生成 3D LUT，不包含该仓库的固件、镜像或 Sony 专有内容。
- FL2/FL3 为近似模拟，非 Sony 原厂算法，也非该仓库的官方发布成果。

## 商标声明

“Sony”“α”“ILCE-7M3”等为 Sony 集团商标，本项目为社区研究项目，与 Sony 无隶属、
无授权、无认可关系，仅供个人学习研究使用。
