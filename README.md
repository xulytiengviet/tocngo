# Gia Phả Dòng Tộc — bản chia sẻ miễn phí

## Tộc Ngô — Dashboard gia phả offline v1.2.0

Font **Be Vietnam Pro** (Google Fonts, Regular/SemiBold, SIL OFL 1.1) nhúng data URI vào HTML, dùng offline và trong bản xuất chỉ xem. Hoa văn chim Lạc được vector hóa từ ảnh mẫu người dùng, đơn giản hóa đường nét và phối vàng đồng; SVG có thể chỉnh sửa tại `public/hoa-van/chim-lac.svg`. Không phải bản sao khảo cổ. Giữ nguyên LocalStorage và định dạng JSON.

**Giao diện Hồn Việt:** sắc bọoc-đô rượu vang, vàng đồng và ngà; họa tiết SVG nguyên bản cách điệu lấy cảm hứng từ trống đồng, chim Lạc, rồng và thuyền cổ. Không phải phục dựng khảo cổ hay xác nhận niên đại dòng họ. Tối ưu bố cục theo kích thước màn hình, vùng chạm, độ tương phản, bàn phím và in giấy. SVG và CSS đều nhúng trực tiếp, không cần mạng. Bản HTML xuất ra dùng cùng giao diện. Kho LocalStorage và cấu trúc JSON không đổi.

[Mở / tải HTML độc lập](public/gia-pha.html) · [Nguồn GitHub Pages](docs/index.html). Không cần Node.js, Supabase, tài khoản hoặc Internet. Trang chính GitHub Pages dùng `index.html` offline tại thư mục gốc. Settings → Pages → Deploy from a branch → main → /(root). Bản React/Supabase cũ vẫn có ở `online.html` khi chạy Vite hoặc build.

- Quản trị: thêm/sửa/xóa hồ sơ, cha/mẹ, nhiều vợ/chồng, chi nhánh, ngày sinh/mất; tính đời theo cha/mẹ và kiểm tra vòng lặp, mã trùng. Cây dùng cha làm nhánh chính, nếu thiếu thì dùng mẹ; hồ sơ chi tiết có cả hai.
- Chọn hồ sơ được chia sẻ; tab Xem gia phả chỉ hiển thị các hồ sơ này. Xuất HTML chỉ xem có tìm kiếm không dấu, lọc đời, mở/thu gọn, in. Không chứa ghi chú nội bộ hoặc hồ sơ chưa chia sẻ; ngày sinh/mất và tiểu sử công khai vẫn có trong file, kiểm tra trước khi gửi.
- Sao lưu JSON thường xuyên (toàn bộ hồ sơ, không mã hóa). Nhập JSON hoặc CSV 23 cột hiện có; dữ liệu CSV mặc định riêng tư và giữ nguyên dòng nguồn trong trường legacy. Trường hợp con nối theo mẹ có hai mã cha/mẹ trùng nhau được chuyển sang quan hệ mẹ. Nhập thay toàn bộ sau khi xác nhận.
- LocalStorage phụ thuộc trình duyệt, hồ sơ người dùng và đường dẫn; file:// có thể khác nhau theo trình duyệt. Không có xác thực thật trong bản offline; tránh dùng trên máy chung. Hai bản HTML giống nhau trong public và docs để phục vụ Vite và Pages.
- Bản online React/Supabase và giấy phép gốc giữ nguyên.


Ứng dụng web quản lý và tra cứu gia phả dạng cây cho một dòng họ: xem cây
theo đời, tìm người không dấu, tra xưng hô, đề xuất sửa thông tin có phê
duyệt, nhật ký sửa kể cả Admin, kiểm tra dữ liệu tự động, xác nhận thông
tin theo chi, nhắc ngày giỗ và in phả đồ khổ lớn 120×240 cm (hai lựa chọn
"Xuất bản in gia phả" hàng ngang và "Xuất phả đồ trực quan" theo cành).

Bản này chỉ kèm dữ liệu giả họ "Mẫu" (44 người, 9 đời) để xem thử, có
đủ các ca thường gặp: nhiều vợ, con nuôi, con nối theo mẹ, liệt sỹ, chưa
rõ còn sống hay đã mất, người ngoài họ lấy vào và nhánh đứt. Không giới
hạn số đời trên cây web. Lưu ý: bản in khổ 120×240 được thiết kế cho
khoảng 9 đời; họ nhiều đời hơn app sẽ báo không vừa khổ thay vì in chữ
quá nhỏ.

## Ảnh chụp màn hình (dữ liệu giả họ Mẫu)

Cây gia phả mở hết 9 đời:

![Cây gia phả họ Mẫu](docs/cay-gia-pha-mau.png)

Chi tiết một người (ca nhiều vợ):

![Chi tiết người họ Mẫu](docs/chi-tiet-nguoi-mau.png)

Bản in gia phả hàng ngang khổ 120×240 cm (họ Mẫu ít người nên cây nằm
giữa khổ; họ đông người cây sẽ trải rộng hơn):

![Bản in gia phả họ Mẫu](docs/ban-in-gia-pha-mau.png)

## Cần chuẩn bị

- Tài khoản [Supabase](https://supabase.com) (gói Free đủ dùng cho một họ).
- Tài khoản [Vercel](https://vercel.com) để triển khai web (gói Free).
- [Node.js](https://nodejs.org) 18 trở lên nếu chạy thử trên máy.

## Cài đặt từng bước

### 1. Lấy mã nguồn

Đăng nhập GitHub, bấm Fork ở góc trên phải để có bản riêng (cần bản này để Vercel tự cập nhật). Không dùng GitHub thì bấm Code > Download ZIP.

### 2. Tạo project Supabase

Tạo project mới của riêng dòng họ bạn, chọn vùng gần Việt Nam
(Singapore). Đặt mật khẩu database và lưu lại cẩn thận.

### 3. Chạy file SQL

Mở **SQL Editor → New query**, dán toàn bộ nội dung `supabase/schema.sql`
và chạy. File này tạo đủ bảng, bucket ảnh `gia-pha-media`, hàm lưu chỉ
Admin và bật RLS: chưa đăng nhập (anon) không đọc, không ghi được gì;
Thành viên chỉ đọc + gửi đề xuất; chỉ Admin ghi dữ liệu chính.

### 4. Tạo tài khoản đăng nhập

Trong **Authentication → Sign In / Providers**, tắt "Confirm email" và tắt
"Allow new users to sign up". Trong **Authentication → Users**, tạo hai
tài khoản với email do bạn tự chọn (email chỉ là tên tài khoản ẩn, người
dùng không phải gõ; có thể là địa chỉ tự đặt, không cần hộp thư thật):

- một email cho tài khoản Admin
- một email cho tài khoản Thành viên dùng chung

Ghi lại hai email này để điền ở bước 5. Hai email sẽ nằm trong mã chạy
trên trình duyệt (ai mở trang cũng xem được), vì vậy đừng dùng email cá
nhân nếu không muốn lộ. Tự đặt mật khẩu của riêng bạn (tối thiểu 6 ký tự). Bản này không có mật
khẩu mặc định ở bất kỳ đâu. Gán vai trò bằng `app_metadata.role`
(`admin` / `member`) cho từng tài khoản trong Authentication → Users.

### 5. Điền biến môi trường

Sao chép `.env.example` thành `.env` và điền URL + anon/publishable key
của project Supabase của bạn (Settings → API Keys), cùng hai email đã tạo
ở bước 4:

```
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
VITE_ADMIN_EMAIL=
VITE_MEMBER_EMAIL=
```

Thiếu `VITE_ADMIN_EMAIL` hoặc `VITE_MEMBER_EMAIL` thì app báo "Chưa cấu
hình" và không đăng nhập được.

### 6. Chạy thử và deploy Vercel

```bash
npm install
npm run dev      # xem thử trên máy
npm run build    # bản triển khai
```

Deploy lên Vercel: import thư mục này thành project mới, đặt bốn biến môi
trường `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `VITE_ADMIN_EMAIL`,
`VITE_MEMBER_EMAIL` ở mục Environment Variables (Production), rồi Deploy.

Supabase gói Free tự tạm dừng project sau khoảng 7 ngày không có truy
cập. App có sẵn lịch chạy hằng ngày `/api/keep-alive` (khai báo trong
`vercel.json`) đọc nhẹ database để giữ project hoạt động, không phụ thuộc
nhắc giỗ hay email. Lịch này dùng các biến Supabase ở trên, không cần cấu
hình thêm; nếu đặt `SUPABASE_URL` + `SUPABASE_SERVICE_ROLE_KEY` thì nó
dùng khóa server. Nhắc giỗ qua email là tùy chọn: đặt
thêm biến phía server `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`,
`RESEND_API_KEY`, `REMINDER_FROM_EMAIL`, `CRON_SECRET` trên Vercel
(tuyệt đối không tiền tố `VITE_`, không đưa vào code/repo).

### 7. Nạp dữ liệu mẫu, rồi nhập họ của bạn

- Đăng nhập Admin, dùng nút nạp dữ liệu mẫu để xem thử họ "Mẫu"
  (`data/gia-pha-mau.csv`, 23 cột).
- Khi dùng thật: xóa dữ liệu mẫu, chuẩn bị file CSV của dòng họ bạn theo
  đúng 23 cột của file mẫu, kiểm tra bằng
  `node scripts/validate-csv.mjs <file.csv>`, rồi đăng nhập Admin và nhập
  qua giao diện (có màn hình So sánh trước khi lưu).
- Ảnh kèm theo là bản không chữ; thay bằng ảnh của dòng họ bạn trong
  `public/images/`, `public/icon-192.png`, `public/icon-512.png`.

## Đăng nhập

Màn hình đầu chỉ có ô mật khẩu Thành viên và nút đăng nhập Admin riêng.
Quyền sửa lấy từ vai trò trong phiên đăng nhập. Admin đổi mật khẩu bằng
nút "Đổi mật khẩu" trong app; quên mật khẩu thì đặt lại trong Supabase
Dashboard (Authentication → Users).

Tài khoản Thành viên là tài khoản dùng chung cho cả họ, nên app không biết
chắc ai đang bấm: người có mật khẩu Thành viên có thể gõ tên người khác khi
xác nhận hay đề xuất sửa. Bù lại, mọi thay đổi đều ghi vào nhật ký (tên đã
gõ, thời gian, giá trị cũ và mới) và Admin hoàn tác được. Chỉ chia mật khẩu
Thành viên trong con cháu trong họ, và đổi mật khẩu khi nghi bị lộ.

Xuất ảnh in khổ 120×240 nên làm trên máy tính. Trên điện thoại hoặc máy
tính bảng (nhất là iPhone/iPad), ảnh khổ lớn có thể ra trắng hoặc thiếu
nét; app sẽ hiện cảnh báo khi mở mục in trên các thiết bị này.

## Giấy phép

PolyForm Noncommercial License 1.0.0 — xem file `LICENSE`. Miễn phí cho
mục đích phi thương mại (dòng họ, gia đình, cộng đồng); không dùng để
kinh doanh, bán lại hay thu phí dịch vụ trên bản này.

Bản quyền © 2026 NGUYỄN VĂN HÁN - GIA TỘC HỌ NGUYỄN - Ô CÁCH

## Ủng hộ dự án

App này miễn phí và sẽ luôn miễn phí cho mọi dòng họ. Tác giả là một người đi làm bình thường, dành nhiều tối và cuối tuần để làm ra nó, tác giả chỉ mong con cháu đời sau giữ được cội nguồn.

Tác giả biết ai cũng có lúc khó khăn, chính tác giả cũng vậy. Nhưng tác giả tin cho đi rồi sẽ nhận lại, và gia phả là thứ dòng họ nào cũng nên có.

Nếu app giúp dòng họ anh chị đỡ được công sức, anh chị có thể mời tác giả một ly cà phê. Khoản nào, dù nhỏ, cũng là động lực để tác giả tiếp tục sửa lỗi, thêm tính năng và hỗ trợ các dòng họ khác.

<img src="docs/qr-ung-ho.jpg" alt="Mã QR ủng hộ dự án" width="240">

Vietcombank – 9973987261 – NGUYEN VAN HAN

Không ủng hộ cũng không sao cả. Anh chị dùng app, giới thiệu cho dòng họ khác và báo lỗi giúp tác giả, như vậy là quý lắm rồi. Tác giả xin cảm ơn anh chị.

## Hướng dẫn cài đặt giúp – gói 699k

Không rành công nghệ mà muốn có người hướng dẫn cài đặt giúp và hướng dẫn
trưởng họ sử dụng? Gói hướng dẫn cài đặt giúp: 699.000đ (chỉ gồm cài đặt;
nhập liệu phả giấy tính riêng theo số người). Đăng ký tại form [Đăng ký cài đặt Gia phả dòng họ](https://forms.gle/jDpmctYAKMNSrrJ28).

Nếu thấy hữu ích, hãy bấm Star cho repo.
