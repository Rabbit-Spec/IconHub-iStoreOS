<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-icon-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/readme-icon-light.png" />
    <img src="docs/readme-icon-light.png" width="110" height="110" alt="IconHub Icon" />
  </picture>
  <h1>IconHub for OpenWrt / iStoreOS</h1>
  <p><strong>Browse online and customize LAN device icons, aliases, and static DHCP leases on OpenWrt &amp; iStoreOS</strong></p>

  <p><a href="https://github.com/Rabbit-Spec/IconHub-iStoreOS/releases"><img src="https://img.shields.io/github/v/release/Rabbit-Spec/IconHub-iStoreOS?label=Version&color=00B4D8&style=flat-square" alt="Version" /></a> <img src="https://img.shields.io/badge/Platform-OpenWrt%20%7C%20iStoreOS%20%7C%20ImmortalWrt-7209B7?style=flat-square" alt="Platform" /> <img src="https://img.shields.io/badge/Package-all%20%28IPK%20%7C%20APK%29-3A86FF?style=flat-square" alt="Package" /> <img src="https://img.shields.io/badge/Icons-5380%2B-0EA5E9?style=flat-square" alt="Icons" /> <img src="https://img.shields.io/badge/License-GPL--3.0-2EC4B6?style=flat-square" alt="License: GPL-3.0" /> <a href="https://space.bilibili.com/7135720"><img src="https://img.shields.io/badge/Bilibili-汤圆__Lyric-FB7299?style=flat-square" alt="Bilibili" /></a></p>

  <p><a href="README.md">简体中文</a> · <strong>English</strong></p>
</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.jpg" />
    <source media="(prefers-color-scheme: light)" srcset="docs/banner-light.jpg" />
    <img src="docs/banner-light.jpg" width="860" alt="IconHub Banner" />
  </picture>
</p>

---

## Background & Architecture

Stock OpenWrt ships without any custom device avatar support. iStoreOS QuickStart (`luci-app-quickstart`) provides basic device icon selection, yet its backend `service.validDeviceIconKey` enforces a hardcoded whitelist of 30 generic keys defined in `device-icons/manifest.json`, leaving smart home appliances, NAS units, consoles, and specific hardware models uncovered while also disallowing custom uploads.

The frontend connects to [Rabbit-Spec/ASUS_Router_Icon](https://github.com/Rabbit-Spec/ASUS_Router_Icon), indexing over 5,380 device icons across 22 categories and 90 subcategories with Chinese, English, full Pinyin, and Pinyin-initial search. Built-in acceleration profiles probe jsDelivr (Fastly / Gcore / default), `ghfast.top`, `gh-proxy.com`, direct GitHub Raw, and custom mirror prefixes. Because the 1.48 MB `dist/icons.json` index can fail under restrictive networks or `uhttpd` CORS setups, the `rpcd` backend provides `proxy_index` to cache `icons.json` under `/tmp/iconhub-cache/` for static HTTP serving and `proxy_fetch` to relay individual images via router `curl` when direct browser requests fail.

Built as an architecture-independent package (`LUCI_PKGARCH:=all`) with no hard dependency on `luci-app-quickstart`, the plugin runs standalone at `/cgi-bin/luci/admin/services/iconhub` on any OpenWrt / ImmortalWrt / iStoreOS build and adapts at runtime:

- **Image Encoding & Storage**: Browser Canvas exports WebP first, falling back to PNG or JPEG based on Alpha channel detection. The `rpcd` service `/usr/libexec/rpcd/luci.iconhub` writes assets atomically to `/etc/iconhub/icons/<MAC>.<webp|png|jpg>`, served directly by `uhttpd` through `/www/luci-static/iconhub/usericons`, alongside `/etc/iconhub/meta.json` and `/etc/iconhub/manifest.json`.
- **Client Discovery & Stock LuCI Fallback**: The backend aggregates IPv4 ARP, `ip -6 neigh`, DHCP leases, UCI `dhcp.@host[]` entries, wireless stations, and QuickStart profiles (`jshn`), keeping IPv6-only clients manageable. `/www/luci-static/resources/view/status/include/99_iconhub.js` (returning `null` UI footprint) provides a zero-layout fallback for stock Status Overview and automatically yields whenever the theme hook is active.
- **QuickStart & Multi-Theme Hooks**: `/etc/init.d/iconhub` idempotently injects `quickstart-hook.js` into `/usr/lib/lua/luci/view/quickstart/main.htm` to intercept `/cgi-bin/luci/istore/lanctrl/v2/devices/`, replace device icons across QuickStart cards, `devicemanagement` rows, and detail drawers, and add an `IconHub 换图标` shortcut button next to each row's detail button. For installed themes (Argon, Bootstrap, MaoFan, etc.), the init script scans `/usr/share/ucode/luci/template/themes/*/footer.ut` and `/usr/lib/lua/luci/view/themes/*/footer.htm` to inject `theme-hook.js`, applying synchronous microtask repairs and `ubus maofan device_save` sync so MaoFan speed polling never flickers device names back to defaults.

---

## Installation & Removal

### Compatibility

| Item | Details |
| :--- | :--- |
| Target Package | `PKGARCH:=all` architecture-independent package for OpenWrt / iStoreOS / ImmortalWrt (`.ipk` and OpenWrt 25+ `.apk`) |
| Dependencies | `+luci-base +rpcd +curl` (`luci-app-quickstart` is optional) |
| Data Paths | `/etc/iconhub/` (icons & aliases), `/etc/config/iconhub` (mirror & hook config), `/tmp/iconhub-cache/` (index cache) |

### Install & Uninstall

1. **iStore App Store**: Install **IconHub** directly from the iStoreOS App Store once published, or upload the `.ipk` / `.apk` build artifacts.
2. **CLI Installation**:

```bash
# IPK systems (OpenWrt 24.10 and earlier / iStoreOS)
opkg install /tmp/luci-app-iconhub_*.ipk /tmp/luci-i18n-iconhub-zh-cn_*.ipk

# APK systems (OpenWrt 25+ / snapshots)
apk add --allow-untrusted /tmp/luci-app-iconhub-*.apk /tmp/luci-i18n-iconhub-zh-cn-*.apk
```

3. **Removal**: Remove `luci-app-iconhub` via iStore or `opkg remove` / `apk del`. Its `prerm` script stops the service, strips QuickStart and theme footer injections, cleans static symlinks, and reloads `rpcd` while preserving `/etc/iconhub/` user icons and aliases.

---

## Usage

Open **Services → IconHub** in LuCI to search or filter detected LAN clients (including IPv6-only devices), switch catalog mirrors, pick any icon from the 5,380+ catalog, or upload custom local images with zoom/padding adjustment before encoding.

Editing a device alias updates `/etc/iconhub/meta.json` and synchronizes with QuickStart (`device-profile`) and MaoFan (`ubus maofan device_save`) when present. On primary routers, you can bind or unbind static DHCP IPv4 leases via UCI `dhcp.@host[]` with a non-disruptive `/etc/init.d/dnsmasq reload`; bypass-router setups (`dhcp.lan.ignore='1'`) display an explicit warning while still allowing local entry edits. From QuickStart device management or the MaoFan client list, click the `IconHub 换图标` button next to the detail button to jump directly to that device.

---

## Repository Layout & Packaging

<details>
<summary>Package structure & iStoreOS store submission workflow</summary>

- `luci-app-iconhub/`: LuCI JS view (`htdocs/luci-static/resources/view/iconhub/main.js`), `rpcd` `ubus` backend (`root/usr/libexec/rpcd/luci.iconhub`), `init.d` hook manager, `quickstart-hook.js`, `theme-hook.js`, `99_iconhub.js`, and Simplified Chinese `.po` translations.
- `app-meta-iconhub/`: iStoreOS store metadata (`Makefile` and `256×256` `logo.png`).

Packaging and store distribution follow three upstream repositories:
1. **Build recipe (`linkease/openwrt-app-actions`)**: `applications/luci-app-iconhub/` builds both `.ipk` and `.apk` (`all`) packages via `Build IPKs`.
2. **Binary packages (`istoreos/istore-repo`, `pending` branch)**: `.ipk` under `bin/packages/all/nas_luci/` and `.apk` under `bin/apks/all/nas_luci/`.
3. **Store metadata (`istoreos/openwrt-app-meta`, `main` branch)**: `applications/app-meta-iconhub/`.

</details>

---

## Author & License

- **Author**: [Rabbit-Spec](https://github.com/Rabbit-Spec)
- **Bilibili**: [汤圆_Lyric](https://space.bilibili.com/7135720)
- **Icon Catalog**: [Rabbit-Spec/ASUS_Router_Icon](https://github.com/Rabbit-Spec/ASUS_Router_Icon)
- **Related Projects**: [Rabbit-Spec/IconHub-ASUSGO](https://github.com/Rabbit-Spec/IconHub-ASUSGO) · [Rabbit-Spec/Portal-High-Bitrate-iStoreOS](https://github.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS) · [Rabbit-Spec/Portal-High-Bitrate-ASUSGO](https://github.com/Rabbit-Spec/Portal-High-Bitrate-ASUSGO) · [Rabbit-Spec/Portal-High-Bitrate-Docker](https://github.com/Rabbit-Spec/Portal-High-Bitrate-Docker) · [Rabbit-Spec/SysPulse-macOS](https://github.com/Rabbit-Spec/SysPulse-macOS)
- **License**: Licensed under GPL-3.0. See [LICENSE](LICENSE).
