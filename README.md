<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-icon-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/readme-icon-light.png" />
    <img src="docs/readme-icon-light.png" width="110" height="110" alt="图标补完计划 Icon" />
  </picture>
  <h1>图标补完计划 (IconHub)</h1>
  <p><strong>在线浏览并为 OpenWrt / iStoreOS 局域网设备补全自定义图标与备注</strong></p>

  <p><a href="https://github.com/Rabbit-Spec/IconHub-iStoreOS/releases"><img src="https://img.shields.io/github/v/release/Rabbit-Spec/IconHub-iStoreOS?label=Version&color=00B4D8&style=flat-square" alt="Version" /></a> <img src="https://img.shields.io/badge/Platform-OpenWrt%20%7C%20iStoreOS%20%7C%20ImmortalWrt-7209B7?style=flat-square" alt="Platform" /> <img src="https://img.shields.io/badge/Package-all%20%28IPK%20%7C%20APK%29-3A86FF?style=flat-square" alt="Package" /> <img src="https://img.shields.io/badge/Icons-5380%2B-0EA5E9?style=flat-square" alt="Icons" /> <img src="https://img.shields.io/badge/License-GPL--3.0-2EC4B6?style=flat-square" alt="License: GPL-3.0" /> <a href="https://space.bilibili.com/7135720"><img src="https://img.shields.io/badge/Bilibili-汤圆__Lyric-FB7299?style=flat-square" alt="Bilibili" /></a></p>

  <p><strong>简体中文</strong> · <a href="README_EN.md">English</a></p>
</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.jpg" />
    <source media="(prefers-color-scheme: light)" srcset="docs/banner-light.jpg" />
    <img src="docs/banner-light.jpg" width="860" alt="图标补完计划 Banner" />
  </picture>
</p>

---

## 背景与实现机制

原生 OpenWrt 没有内置局域网设备自定义头像功能；iStoreOS 自带的 `luci-app-quickstart` 虽然支持改图标，但后端 `service.validDeviceIconKey` 将可选值硬编码限制在内置 `device-icons/manifest.json` 的 30 个通用分类 key 内，无法识别米家家电、NAS、游戏主机或具体型号，也不支持用户自行上传图片。

前端直接对接图库仓库 [Rabbit-Spec/ASUS_Router_Icon](https://github.com/Rabbit-Spec/ASUS_Router_Icon) 的 `dist/icons.json` 与 `128x128` 缩略图目录，目前收录超过 5,380 张设备图标，覆盖 22 个主品牌分类与 90 个细分目录，支持中文、英文、全拼及拼音首字母组合搜索。考虑到路由器所在宽带可能未配置外网代理，插件内置 jsDelivr（Fastly / Gcore / 默认）、`ghfast.top`、`gh-proxy.com`、GitHub Raw 直连以及自定义前缀并自动探测测速；因为完整索引 `icons.json` 体积约 1.48 MB 且部分网关不支持直接跨域拉取，`rpcd` 后端提供了 `proxy_index` 将索引缓存在 `/tmp/iconhub-cache/icons.json` 后由 `uhttpd` 静态提供，`proxy_fetch` 则负责在浏览器跨域失败时代拉单张图标。

为了不绑定单一固件或主题，插件本身采用架构无关的纯前端/脚本方案（`LUCI_PKGARCH:=all`），不强依赖 `luci-app-quickstart`，在标准 OpenWrt / ImmortalWrt 发行版上以独立管理页（`/cgi-bin/luci/admin/services/iconhub`）运行，并在运行时按环境自动注入联动逻辑：

- **图像编码与存储**：浏览器端 Canvas 优先导出为体积更小的 WebP，不支持时按图像 Alpha 通道自动回退为 PNG 或 JPEG，经 `rpcd` 后端 `/usr/libexec/rpcd/luci.iconhub` 写入 `/etc/iconhub/icons/<MAC>.<webp|png|jpg>`，再通过 `/www/luci-static/iconhub/usericons` 软链接交由 `uhttpd` 静态直出；设备备注与聚合清单分别维护在 `/etc/iconhub/meta.json` 与 `/etc/iconhub/manifest.json`。
- **终端聚合与无状态页兜底**：`luci.iconhub` 后端同时汇总 IPv4 ARP、`ip -6 neigh`、DHCP 租约、UCI `dhcp.@host[]` 静态条目、无线关联表以及 QuickStart 设备档案（`jshn` 解析），纯 IPv6 在线设备也能被识别并参与改名和换图标；`/www/luci-static/resources/view/status/include/99_iconhub.js`（渲染返回 `null`）作为原生「状态 → 概览」的零版面兜底扩展，检测到主题钩子运行后会自动退让。
- **QuickStart 与全主题双层兼容**：`/etc/init.d/iconhub` 启动时幂等向 `/usr/lib/lua/luci/view/quickstart/main.htm` 注入 `quickstart-hook.js`，拦截 `/cgi-bin/luci/istore/lanctrl/v2/devices/` 并结合 `manifest.json` 替换首页设备卡片、`devicemanagement` 列表和详情抽屉图标，并在操作列「详情」按钮左侧和抽屉内附上风格对齐的 `IconHub 换图标` 快捷入口；针对 Argon、Bootstrap、MaoFan 等主题，init 脚本自动扫描 `/usr/share/ucode/luci/template/themes/*/footer.ut` 与 `/usr/lib/lua/luci/view/themes/*/footer.htm` 注入统一的 `theme-hook.js`，对 MaoFan 主页终端表实现微任务同步修正并同步写入 `ubus maofan device_save`，避免网速轮询时出现名称闪烁。

---

## 安装与卸载

### 支持平台

| 项目 | 说明 |
| :--- | :--- |
| 目标平台 | `PKGARCH:=all` 架构无关包，通吃 OpenWrt / iStoreOS / ImmortalWrt 全硬件架构，提供 `.ipk` 与 OpenWrt 25+ `.apk` 双格式 |
| 系统依赖 | `+luci-base +rpcd +curl`，不强制要求安装 `luci-app-quickstart` |
| 数据路径 | `/etc/iconhub/` 保存自定义图标与备注，`/etc/config/iconhub` 保存仓库与钩子开关，`/tmp/iconhub-cache/` 保存索引缓存 |

### 安装与卸载方式

1. **iStore 软件中心安装**：上架后可直接在 iStoreOS 软件中心搜索 **IconHub 图标补完计划** 一键安装，或上传从 GitHub Actions 编译产出的安装包。
2. **命令行离线安装**：将 `luci-app-iconhub` 与简体中文语言包 `luci-i18n-iconhub-zh-cn` 上传至路由器 `/tmp/` 后安装：

```bash
# IPK 固件（OpenWrt 24.10 及以下 / iStoreOS）
opkg install /tmp/luci-app-iconhub_*.ipk /tmp/luci-i18n-iconhub-zh-cn_*.ipk

# APK 固件（OpenWrt 25+ / 新版快照）
apk add --allow-untrusted /tmp/luci-app-iconhub-*.apk /tmp/luci-i18n-iconhub-zh-cn-*.apk
```

3. **卸载**：在软件中心或命令行执行 `opkg remove luci-app-iconhub`（或 `apk del luci-app-iconhub`）。`prerm` 阶段会自动停止服务、撤销 QuickStart 与各主题页脚注入、清理静态软链接并刷新 `rpcd`；已保存的 `/etc/iconhub/` 设备图标与备注文件会保留，重装插件后自动恢复生效。

---

## 使用说明

安装完成后在 LuCI 侧边栏进入 **服务 → IconHub 图标补完计划**，界面会聚合列出路由器识别到的局域网设备（含纯 IPv6 设备），顶部提供关键词搜索框、在线/已设/未设状态筛选及镜像源切换。选中任一设备后可在右侧图库中按品牌目录或拼音关键词检索并点击更换图标，也可点击「上传本地图」在前端缩放或补边后直接编码写入路由器。

在 **编辑设备** 面板内修改备注时，插件会写入 `/etc/iconhub/meta.json`，并在系统存在对应组件时同步推送到 iStoreOS QuickStart（`device-profile`）与 MaoFan（`ubus maofan device_save`）以保持各页面显示一致。主路由模式下可直接在同一面板配置或解绑 DHCP 静态 IP（修改 UCI `dhcp.@host[]` 并仅执行 `/etc/init.d/dnsmasq reload`，不会中断现有连接）；若当前处于旁路由模式（`dhcp.lan.ignore='1'`），页面会给出提示但仍允许维护本地静态条目。在 iStoreOS 首页「局域网设备管理」或 MaoFan 主页终端卡片中，也可直接点击每行「详情」按钮左侧的 `IconHub 换图标` 胶囊跳转到对应设备。

---

## 目录结构与上架构建

<details>
<summary>目录结构与 iStoreOS 软件中心构建说明</summary>

- `luci-app-iconhub/`：LuCI JS 前端视图（`htdocs/luci-static/resources/view/iconhub/main.js`）、`rpcd` `ubus` 后端（`root/usr/libexec/rpcd/luci.iconhub`）、`init.d` 服务脚本、QuickStart 钩子（`quickstart-hook.js`）、多主题钩子（`theme-hook.js`）、状态概览兜底模块（`99_iconhub.js`）及翻译文件（`po/zh_Hans/iconhub.po`）。
- `app-meta-iconhub/`：iStoreOS 软件中心元数据（`Makefile` 与 `256×256` `logo.png`）。

软件中心上架分三部分协同维护：
1. **编译配方（`linkease/openwrt-app-actions`）**：将 `luci-app-iconhub/` 置于 `applications/luci-app-iconhub/`，通过 `Build IPKs` 工作流构建出 `all` 架构的 `.ipk` 与 `.apk` 双格式包（含 `luci-i18n-iconhub-zh-cn`）。
2. **包仓库分发（`istoreos/istore-repo`）**：将 `.ipk` 放入 `bin/packages/all/nas_luci/`、`.apk` 放入 `bin/apks/all/nas_luci/` 并向 `pending` 分支提交 PR。
3. **商店元数据（`istoreos/openwrt-app-meta`）**：将 `app-meta-iconhub/` 提交至 `applications/app-meta-iconhub/`。

</details>

---

## 作者与开源协议

- **作者**：[Rabbit-Spec](https://github.com/Rabbit-Spec)
- **Bilibili 频道**：[汤圆_Lyric](https://space.bilibili.com/7135720)
- **配套图标仓库**：[Rabbit-Spec/ASUS_Router_Icon](https://github.com/Rabbit-Spec/ASUS_Router_Icon)
- **关联项目**：[Rabbit-Spec/IconHub-ASUSGO](https://github.com/Rabbit-Spec/IconHub-ASUSGO) · [Rabbit-Spec/Portal-High-Bitrate-iStoreOS](https://github.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS) · [Rabbit-Spec/Portal-High-Bitrate-ASUSGO](https://github.com/Rabbit-Spec/Portal-High-Bitrate-ASUSGO) · [Rabbit-Spec/Portal-High-Bitrate-Docker](https://github.com/Rabbit-Spec/Portal-High-Bitrate-Docker) · [Rabbit-Spec/SysPulse-macOS](https://github.com/Rabbit-Spec/SysPulse-macOS)
- **开源协议**：本项目基于 GPL-3.0 协议开源，见 [LICENSE](LICENSE)。
