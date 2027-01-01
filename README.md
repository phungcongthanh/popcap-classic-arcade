# PopCap Classic Arcade 🎮

Trang web tĩnh (HTML5 Canvas + JavaScript + Web Audio API) tổng hợp **18 tựa game kinh điển phong cách PopCap** chơi trực tiếp trên trình duyệt — không cần cài đặt, tự động lưu kỷ lục bằng `localStorage`, hỗ trợ giao diện Sáng/Tối.

## 18 tựa game có sẵn

| # | Tên game | Thể loại |
|---|---|---|
| 1 | Bejeweled (Xếp Đá Quý) | Xếp hình |
| 2 | Chuzzle Deluxe (Xếp Bóng Lông Xù) | Xếp hình |
| 3 | Bejeweled Twist (Xoay Đá Quý 2×2) | Xếp hình |
| 4 | Big Money Deluxe (Bấm Xu Tiền Vàng) | Xếp hình |
| 5 | Zuma (Ếch Bắn Bi) | Bắn bi |
| 6 | Peggle (Bắn Bi Chốt) | Bắn bi |
| 7 | Peggle Nights (Bắn Bi Chốt Đêm) | Bắn bi |
| 8 | Dynomite Deluxe (Bắn Trứng Khủng Long) | Bắn bi |
| 9 | Feeding Frenzy (Cá Lớn Nuốt Cá Bé) | Hành động |
| 10 | Heavy Weapon (Xe Tăng Hạng Nặng) | Hành động |
| 11 | Hammer Heads (Đập Thần Lùn) | Hành động |
| 12 | Plants vs. Zombies Mini (Hoa Quả Nổi Giận) | Chiến thuật |
| 13 | Rocket Mania (Xoay Ống Châm Pháo) | Giải đố |
| 14 | Alchemy Deluxe (Giả Kim Thuật) | Giải đố |
| 15 | Mummy Maze (Mê Cung Xác Ướp) | Giải đố |
| 16 | Typer Shark (Gõ Chữ Diệt Cá Mập) | Từ vựng |
| 17 | Bookworm Deluxe (Nối Chữ Tiếng Anh) | Từ vựng |
| 18 | Insaniquarium Mini (Nuôi Cá Ảo) | Nuôi cá |

## Triển khai miễn phí lên Cloudflare Pages

1. Đăng nhập [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Chọn repository **`popcap-classic-arcade`**.
3. Cấu hình build:
   - **Framework preset**: `None`
   - **Build command**: *(để trống)*
   - **Build output directory**: `/` (hoặc `.`)
4. Bấm **Save and Deploy** — sau ~20 giây sẽ có link `https://popcap-classic-arcade.pages.dev` miễn phí vĩnh viễn!
