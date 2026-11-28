<p align="center">
  <a href="https://github.com/YomiHub-Project/Yomi-Game-Mode"><img width=160px height=160px src="https://raw.githubusercontent.com/YomiHub-Project/Yomi-Logo/main/Yomi-Game%20Mode.png" alt="Yomi-Game Mod Launcher"></a>
</p>

<h3 align="center">Blue-Archive-Mod-Tool-Yomi</h3>

<div align="center">

[![Status](https://img.shields.io/badge/status-active-success.svg)]()
[![Extension](https://img.shields.io/badge/extension-ba%201.0.0-blue.svg)](extension.json)
[![Launcher](https://img.shields.io/badge/launcher-%E2%89%A5%200.0.4-orange.svg)](https://github.com/YomiHub-Project/Yomi-Game-Mode/releases)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)

</div>

---

<p align="center"> Extension <b>Blue Archive</b> cho <a href="https://github.com/YomiHub-Project/Yomi-Game-Mode">Yomi-Game Mod Launcher</a>: quản lý mod skin/asset (thay tệp, có sao lưu và khôi phục), tìm mod và khởi chạy game.
    <br> Blue Archive extension for Yomi-Game Mod Launcher: skin/asset mod manager (file replacement with backup/restore), mod search and game launch.
</p>

## 📝 Mục lục / Table of Contents
- [Giới thiệu / About](#about)
- [Bắt đầu / Getting Started](#getting_started)
- [Sử dụng / Usage](#usage)
- [Định dạng / Format](#format)
- [Tác giả / Authors](#authors)
- [Ghi nhận / Acknowledgements](#acknowledgement)

## 🧐 Giới thiệu / About <a name = "about"></a>
Mỗi game trong Yomi-Game Mod Launcher là một *extension* (mô hình kho extension của Aniyomi / Mangayomi / Nekoyomi).
Kho này chỉ chứa tệp mô tả `extension.json` — **không chứa mã thực thi**.

- Mã extension: `ba` · phiên bản `1.0.0` · cần launcher ≥ `0.0.4`
- Kiểu mod: **asset** (`modType: asset`, `inject: none`) — game không dùng 3Dmigoto; mod là các tệp thay thế tài nguyên game
- Tệp thực thi: `BlueArchive.exe` (được chọn exe bất kỳ: `exeAny: true`)
- Tìm mod: GameBanana (game id 22951); AyakaMods khi bật NSFW 18+
- Chỉ hỗ trợ **mod hình ảnh/skin**. Không hỗ trợ bot, macro tự động, chỉnh bộ nhớ, vượt anti-cheat.

## 🏁 Bắt đầu / Getting Started <a name = "getting_started"></a>
Extension chính thức được nhúng sẵn trong launcher **0.0.4+**. Để cập nhật hoặc cài lại:
**Cài đặt → Extension → Kiểm tra cập nhật extension** (hoặc **Thêm repo extension** → `YomiHub-Project/Blue-Archive-Mod-Tool-Yomi`).

Built into launcher 0.0.4+. Update/reinstall: **Settings → Extensions → Check for extension updates** (or **Add extension repo**).

## 🎈 Sử dụng / Usage <a name="usage"></a>
1. Chọn **Blue Archive** ở thanh bên → **Tự dò** hoặc **Chọn tệp game**.
2. **Nhập mod** (.zip/.7z/.rar hoặc thư mục). Cấu trúc tệp trong mod phải giống thư mục game, ví dụ `BlueArchive_Data\StreamingAssets\...\*.bundle`.
3. Bật mod → launcher sao lưu tệp gốc rồi chép tệp mod. Tắt mod → trả lại tệp gốc.
4. Sau khi game cập nhật: **Áp dụng lại**. Muốn trả game về nguyên bản: **Khôi phục game gốc**.

> ⚠️ Mod có thể vi phạm điều khoản dịch vụ của game. Người dùng tự chịu rủi ro với tài khoản của mình.

## 📄 Định dạng / Format <a name = "format"></a>
Xem [Hướng dẫn tạo Extension](https://github.com/YomiHub-Project/Yomi-Game-Mode/blob/main/docs/EXTENSION_GUIDE.md) (đặc tả đầy đủ các trường của `extension.json`).
Khi sửa `extension.json` hãy tăng `version` để launcher nhận bản cập nhật.

## ✍️ Tác giả / Authors <a name = "authors"></a>
- [YomiHub-Project](https://github.com/YomiHub-Project) — Publisher: **Yomi-Project**

## 🎉 Ghi nhận / Acknowledgements <a name = "acknowledgement"></a>
- Tham khảo: SchaleDB/SchaleDB, Agent-0808/BA-Modding-Toolkit, lihaohong6/BlueArchiveModels, dungdinhmanh/Blue-Archive-Linux; GameBanana API; mô hình extension của Aniyomi / Mangayomi.
- Tên và nhãn hiệu game thuộc về chủ sở hữu tương ứng; dự án không liên kết với nhà phát hành.

## Giấy phép / License
GPL-3.0 — xem [LICENSE](LICENSE).
