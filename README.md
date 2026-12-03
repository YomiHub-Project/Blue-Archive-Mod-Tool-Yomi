<p align="center">
  <a href="https://github.com/YomiHub-Project/Yomi-Game-Mode"><img width=120px height=120px src="https://raw.githubusercontent.com/YomiHub-Project/Yomi-Logo/main/Yomi-Game%20Mode.png" alt="Yomi-Game Mod Launcher"></a>
  <img width=96px height=96px src="https://yomihub-project.github.io/Yomi-Website/game-mod/icons/ba.png" alt="Blue Archive">
</p>

<h3 align="center">Blue-Archive-Mod-Tool-Yomi</h3>

<div align="center">

[![Status](https://img.shields.io/badge/status-active-success.svg)]()
[![Extension](https://img.shields.io/badge/extension-ba%201.1.0-blue.svg)](extension.json)
[![Launcher](https://img.shields.io/badge/launcher-%E2%89%A5%200.1.0-orange.svg)](https://github.com/YomiHub-Project/Yomi-Game-Mode/releases)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)

</div>

---

<p align="center"> Extension <b>Blue Archive</b> cho <a href="https://github.com/YomiHub-Project/Yomi-Game-Mode">Yomi-Game Mod Launcher</a>: Quản lý mod skin/asset (thay tệp AssetBundle, có sao lưu/khôi phục) cho Blue Archive (PC/Steam).
    <br> Blue Archive extension for Yomi-Game Mod Launcher: Skin/asset mod manager (AssetBundle replacement with backup/restore) for Blue Archive (PC/Steam).
</p>

## 📝 Mục lục / Table of Contents
- [Giới thiệu / About](#about)
- [Cấu trúc gói 0.1.0 / Package layout](#package)
- [Bắt đầu / Getting Started](#getting_started)
- [Sử dụng / Usage](#usage)
- [Kiểm thử / Running the tests](#tests)
- [Phát hành / Deployment](#deployment)
- [Xây dựng bằng / Built Using](#built_using)
- [Đóng góp / Contributing](#contributing)
- [Tác giả / Authors](#authors)
- [Ghi nhận / Acknowledgements](#acknowledgement)

## 🧐 Giới thiệu / About <a name = "about"></a>
Mỗi game trong Yomi-Game Mod Launcher là một *extension* (mô hình kho extension của Aniyomi / Mangayomi / Nekoyomi). Extension **không nhúng sẵn** trong app: launcher đọc danh mục từ [Yomi-Website / game-mod](https://yomihub-project.github.io/Yomi-Website/game-mod/) rồi tải `extension.json` và các tệp dữ liệu từ kho này.

| | |
|---|---|
| Mã extension | `ba` |
| Phiên bản | `1.1.0` (cần launcher ≥ `0.0.4`; gói dữ liệu dùng từ `0.1.0`) |
| Kiểu mod | Mod asset (chép đè tệp game, có sao lưu) |
| Tệp game | `BlueArchive.exe` |
| Nguồn tìm mod | [GameBanana](https://gamebanana.com/games/22951) |

- Chỉ hỗ trợ **mod hình ảnh/skin**. Không có bot, macro, chỉnh bộ nhớ, vượt anti-cheat hay gian lận.

## 📦 Cấu trúc gói 0.1.0 / Package layout <a name = "package"></a>
| Thư mục | Nội dung |
|---|---|
| `extension.json` | mô tả game + `files[]` (đường dẫn, SHA-256, kích thước, URL ghim theo commit) + `code{}` |
| `data/` | dữ liệu riêng game (bảng nhân vật, bảng sửa hash, bảng sửa mod…) và `menu_mods.json` (chuẩn Menu Mods 51 mục, giống hệt ở mọi extension) |
| `src/windows/` | mã C++ riêng game (game này chỉ dùng engine chung của lõi app) — build lấy về theo `extensions.lock` |
| `src/android/` | phần Kotlin riêng game cho app Android (khi có) |

**Chống trùng lặp khi tải:** app lưu mỗi tệp đúng **một lần** trong kho nội dung theo SHA-256 (`Data\Extensions\store\<aa>\<sha256>`). Tệp đã có (cùng SHA-256, từ extension khác hoặc bản trước) không tải lại; cập nhật extension chỉ tải tệp đã đổi; gỡ extension chỉ xoá tệp không còn extension nào dùng.

| Tệp | Vai trò | Kích thước | SHA-256 |
|---|---|---|---|
| `data/menu_mods.json` | menu | 2,520 B | `d7a21d0e29c1…` |

Mã nguồn ghim: `YomiHub-Project/Blue-Archive-Mod-Tool-Yomi@63dcc951fc`.

## 🏁 Bắt đầu / Getting Started <a name = "getting_started"></a>
### Yêu cầu / Prerequisites
- [Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode/releases/latest) ≥ `0.1.0` (Windows 7 SP1+ x86/x64, Windows 10+ ARM64, Android 6.0+, Linux qua Wine/Proton).
- Đã cài Blue Archive.

### Cài đặt / Installing
1. Mở launcher → **Cài đặt → Extension → Kho Extension** → chọn **Blue Archive** → **Cài đặt**.
2. Hoặc **Thêm Repo Extension** → dán `YomiHub-Project/Blue-Archive-Mod-Tool-Yomi` (hoặc link website `https://yomihub-project.github.io/Yomi-Website/game-mod/`).

Open the launcher → **Settings → Extensions → Extension catalog** → **Blue Archive** → **Install**, or **Add extension repo** → `YomiHub-Project/Blue-Archive-Mod-Tool-Yomi`.

## 🎈 Sử dụng / Usage <a name="usage"></a>
1. Chọn **Blue Archive** ở thanh bên → **Tự dò game** hoặc **Chọn file game**.
2. **Nhập mod** (.zip/.7z/.rar/.tar/.gz/.xz/.cab/.iso, tệp chia phần, thư mục) hoặc **Tìm mod** ngay trong app (trình duyệt trong app trên Windows 10+/Android).
3. Menu Mods 51 mục giống nhau ở mọi game: bật/tắt, preset, playlist, Mod Menu (Skin), sửa skin sau cập nhật game, kiểm tra cập nhật mod…
4. Bật/tắt extension: **Cài đặt → Extension** (mod được giữ nguyên).

> ⚠️ Mod có thể vi phạm điều khoản dịch vụ của game. Người dùng tự chịu rủi ro với tài khoản của mình.

## 🔧 Kiểm thử / Running the tests <a name = "tests"></a>
Launcher kiểm tra `extension.json` khi cài (JSON hợp lệ, `id` an toàn, tên exe không chứa đường dẫn, `files[]`: đường dẫn tương đối an toàn, SHA-256 64 hex, URL https) và kiểm SHA-256 từng tệp sau khi tải. Kiểm thử tự động: `YomiGameModLauncher.exe --selftest --exit` (mục v10 + ExtStore).

## 🚀 Phát hành / Deployment <a name = "deployment"></a>
Sửa `data/` hoặc `src/` → push → chạy `tools_src/make_ext_packages.py manifest` trong repo [Yomi-Game-Mode](https://github.com/YomiHub-Project/Yomi-Game-Mode) (ghi lại `files[]` theo commit mới, tăng `version`, cập nhật `extensions.lock` và danh mục Yomi-Website) → push. Launcher hiện **"Có bản cập nhật"**.

## ⛏️ Xây dựng bằng / Built Using <a name = "built_using"></a>
- JSON — [Hướng dẫn tạo Extension](https://github.com/YomiHub-Project/Yomi-Game-Mode/blob/main/docs/EXTENSION_GUIDE.md)
- [Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode) — C++17 / Win32 native (Windows), Kotlin / Jetpack Compose (Android)

## 🤝 Đóng góp / Contributing <a name = "contributing"></a>
Mở issue hoặc pull request. Giữ nguyên tắc: chỉ mod hình ảnh, không gian lận, không đóng gói tài sản thương hiệu.

## ✍️ Tác giả / Authors <a name = "authors"></a>
- [YomiHub-Project](https://github.com/YomiHub-Project) — Publisher: **Yomi-Project** (extension, manifest, launcher).
- Tác giả các dự án GitHub liên quan tới game này / Authors of the related GitHub projects:
  - [dungdinhmanh/Blue-Archive-Linux](https://github.com/dungdinhmanh/Blue-Archive-Linux) — tác giả **dungdinhmanh**, giấy phép GPL-3.0 (đã tích hợp: Linux/Wine)
  - [SchaleDB/SchaleDB](https://github.com/SchaleDB/SchaleDB) — tác giả **SchaleDB**, giấy phép Không có LICENSE (tham khảo: tên nhân vật cho Skin Menu)
  - [dungdinhmanh/BlueArchiveAPI](https://github.com/dungdinhmanh/BlueArchiveAPI) — tác giả **dungdinhmanh**, giấy phép AGPL-3.0 (tham khảo)
  - [lihaohong6/BlueArchiveModels](https://github.com/lihaohong6/BlueArchiveModels) — tác giả **lihaohong6**, giấy phép Không có LICENSE (tham khảo)
  - [Agent-0808/BA-Modding-Toolkit](https://github.com/Agent-0808/BA-Modding-Toolkit) — tác giả **Agent-0808**, giấy phép GPL-3.0 (đã tích hợp)
  - [dungdinhmanh/blue-archive-data](https://github.com/dungdinhmanh/blue-archive-data) — tác giả **dungdinhmanh**, giấy phép Không có LICENSE (tham khảo)
  - [Agent-0808/BA-Favorites](https://github.com/Agent-0808/BA-Favorites) — tác giả **Agent-0808**, giấy phép MIT (tham khảo: tiện ích/dữ liệu BA (thay font/thuật ngữ, ID nhân vật))
  - [Agent-0808/BA-Font-Replacer](https://github.com/Agent-0808/BA-Font-Replacer) — tác giả **Agent-0808**, giấy phép GPL-3.0 (tham khảo: tiện ích/dữ liệu BA (thay font/thuật ngữ, ID nhân vật))
  - [Agent-0808/BA-Term-Replacer](https://github.com/Agent-0808/BA-Term-Replacer) — tác giả **Agent-0808**, giấy phép GPL-3.0 (tham khảo: tiện ích/dữ liệu BA (thay font/thuật ngữ, ID nhân vật))
  - [Agent-0808/BA-characters-internal-id](https://github.com/Agent-0808/BA-characters-internal-id) — tác giả **Agent-0808**, giấy phép MIT (tham khảo: tiện ích/dữ liệu BA (thay font/thuật ngữ, ID nhân vật))
  - [Agent-0808/Blue-Archive-Mod-Loader](https://github.com/Agent-0808/Blue-Archive-Mod-Loader) — tác giả **Agent-0808**, giấy phép Không có LICENSE (tham khảo: tham khảo nạp mod BA (app dùng cách chép asset))
  - [Agent-0808/bluearchive-api-kivowiki](https://github.com/Agent-0808/bluearchive-api-kivowiki) — tác giả **Agent-0808**, giấy phép Không có LICENSE (tham khảo: tiện ích/dữ liệu BA (thay font/thuật ngữ, ID nhân vật))
- Danh sách đầy đủ (gồm dự án không tích hợp và lý do): **[CREDITS.md](CREDITS.md)**.

## 🎉 Ghi nhận / Acknowledgements <a name = "acknowledgement"></a>
- Mô hình extension: aniyomiorg/aniyomi, kodjodevf/mangayomi, Seguaz/Nekoyomi. Quản lý mod: SpectrumQT/XXMI-Launcher, SilvVF/HoyoModManagerGo, jpbhatt21 & uyujkk/Integrated Mod Manager, Nexus-Mods/NexusMods.App.
- Website: [Yomi-Website](https://yomihub-project.github.io/Yomi-Website/game-mod/) · [Tải về](https://yomihub-project.github.io/Yomi-Website/game-mod/download.html) · [Hướng dẫn](https://yomihub-project.github.io/Yomi-Website/game-mod/guide.html).
- Tên, logo và nhãn hiệu game thuộc về chủ sở hữu tương ứng; dự án không liên kết với nhà phát hành.

## Giấy phép / License
GPL-3.0 — xem [LICENSE](LICENSE).
