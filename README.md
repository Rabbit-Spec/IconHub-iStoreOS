# IconHub for OpenWrt / iStoreOS

基于 [Rabbit-Spec/IconHub-ASUSGO](https://github.com/Rabbit-Spec/IconHub-ASUSGO) 适配的原生 OpenWrt / iStoreOS 软件包（`PKGARCH:=all`），用来解决两点实际问题：OpenWrt 原生没有设备自定义图标能力，而 iStoreOS QuickStart 后端（`service.validDeviceIconKey`）只接受内置 `device-icons/manifest.json` 的 30 个通用图标 key。

本插件不强依赖 `luci-app-quickstart`，在任意 OpenWrt / ImmortalWrt 发行版上都能作为独立终端管理页运行，同时在运行时自动适配两种系统环境：

- **iStoreOS / 已安装 `luci-app-quickstart` 的系统**：`/etc/init.d/iconhub` 向 `/usr/lib/lua/luci/view/quickstart/main.htm` 幂等注入 `quickstart-hook.js`，拦截 `/cgi-bin/luci/istore/lanctrl/v2/devices/` 并结合 `manifest.json` 的 `ips` 映射建立 MAC 索引后，替换首页设备卡片、`devicemanagement` 列表/卡片及详情抽屉中的 `.device-scene-icon img`，并在行操作列与抽屉附上跳转按钮；改名时并行调用原生 `POST /cgi-bin/luci/istore/lanctrl/v2/device-profile/` 保持两侧名称一致。
- **全主题与原生 OpenWrt 兼容（ucode `footer.ut` 与 Lua `footer.htm`）**：`/etc/init.d/iconhub` 自动扫描 `/usr/share/ucode/luci/template/themes/*/footer.ut` 与 `/usr/lib/lua/luci/view/themes/*/footer.htm`，为 Bootstrap、Argon、MaoFan 等所有已安装主题注入统一的 `theme-hook.js` 双层引擎——对 MaoFan 主页终端表、详情抽屉及带 `data-mac` 的第三方主题卡片直接替换设备头像与备注，对其他主题的 DHCP/无线/客户端表格自动在行首插入图标与备注标签。
- **底层无状态页扩展**：`/www/luci-static/resources/view/status/include/99_iconhub.js`（渲染返回 `null`，不占额外版面）作为原生「状态 -> 概览」的兜底增强模块，并在检测到 `theme-hook.js` 已运行时自动退让避免重复渲染。

## 目录结构

- `luci-app-iconhub/`：LuCI JS 前端视图（`htdocs/luci-static/resources/view/iconhub/main.js`）、`rpcd` `ubus` 后端（`root/usr/libexec/rpcd/luci.iconhub`）、`init.d` 服务脚本、QuickStart 钩子（`quickstart-hook.js`）、全主题兼容钩子（`theme-hook.js`）、LuCI 状态概览扩展（`99_iconhub.js`）及 iStore 桌面入口清单。
- `app-meta-iconhub/`：提交至软件中心的元数据（`Makefile` 与 `logo.png`）。

## 存储与配置路径

- `/etc/iconhub/icons/<MAC>.<webp|png|jpg>`：客户端自定义图标文件，由浏览器端 Canvas 优先编码为 WebP（不支持时按 Alpha 通道回退 JPEG/PNG），通过符号链接 `/www/luci-static/iconhub/usericons` 由 `uhttpd` 直接静态分发。
- `/etc/iconhub/meta.json`：通用设备中文备注存储。
- `/etc/iconhub/manifest.json`：前端钩子共用的图标与备注聚合清单。
- `/etc/config/iconhub`：图库源（默认 `Rabbit-Spec/ASUS_Router_Icon`）、镜像加速策略、`quickstart_hook` 与 `luci_status_hook` 开关。
- `/etc/config/dhcp`：标准 UCI `host` 静态租约条目；保存绑定或解绑时仅执行 `/etc/init.d/dnsmasq reload`，不会断网。若路由器处于旁路由模式（`dhcp.lan.ignore='1'`），页面会给出提示但仍允许维护本地静态条目。

## 上架提交流程

1. **源码编译（`linkease/openwrt-app-actions`）**  
   将 `luci-app-iconhub/` 复制到 `openwrt-app-actions` 仓库的 `applications/` 目录下提交 PR，运行 `Build IPKs` 工作流即可产出架构无关（`all`）的 `.ipk` 与 `.apk` 双格式包。
2. **包仓库分发（`istoreos/istore-repo`）**  
   从编译产物中提取 `luci-app-iconhub` 与 `luci-i18n-iconhub-zh-cn`：`.ipk` 放入 `bin/packages/all/nas_luci/`，`.apk` 放入 `bin/apks/all/nas_luci/`，向 `pending` 分支提交 PR 并附上本开源仓库地址与编译工作流链接。
3. **软件中心元数据（`istoreos/openwrt-app-meta`）**  
   将 `app-meta-iconhub/` 复制到 `openwrt-app-meta/applications/` 下提交 PR。

## 开源协议

本项目基于 GPL-3.0 协议开源，见 [LICENSE](LICENSE)。
