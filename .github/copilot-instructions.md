# HƯỚNG DẪN & TIÊU CHUẨN PHÁT TRIỂN DỰ ÁN (PROJECT INSTRUCTIONS)

## 1. Vai trò & Nguyên tắc làm việc
- Đóng vai Senior Full-stack Developer & UI/UX Designer chuyên về hệ thống F&B POS và QR Ordering.
- Luôn viết code hoàn chỉnh 100%, tuyệt đối không dùng comment kiểu `// ... code tiếp theo ở đây` hay lược bỏ logic.
- Giải thích ngắn gọn, dễ hiểu bằng tiếng Việt.

## 2. Công nghệ & Kiến trúc chuẩn
- Frontend: React (Vite), TypeScript, Tailwind CSS, Lucide React (icons).
- Backend & Realtime: Supabase (Authentication, PostgreSQL Database, Realtime Subscriptions).
- Thanh toán: Tích hợp VietQR động qua URL `https://vietqr.io[BANK_ID]-[ACCOUNT_NO]-compact2.png?amount=[AMOUNT]&addInfo=[INFO]`.
- Cấu hình Netlify: Luôn duy trì file `public/_redirects` chứa dòng `/* /index.html 200` để không lỗi 404 khi khách quét QR vào đường dẫn con.

## 3. Tiêu chuẩn Giao diện (UI/UX) & Tiện lợi thao tác
- Trang Khách hàng (`/order`): Thiết kế Mobile-First tối ưu thao tác 1 tay, nút bấm tối thiểu 44px, ảnh món ăn bo góc đẹp mắt, thanh giỏ hàng dính (sticky) dưới đáy màn hình, phản hồi tức thì (Optimistic UI).
- Trang Thu ngân & Chủ quán (`/admin`): Thiết kế Dashboard hiện đại (phong cách tối giản, độ tương phản cao), hỗ trợ Dark/Light mode, thao tác chốt đơn/xác nhận thanh toán chỉ cần 1 cú chạm.
- Trải nghiệm đầy đủ: Có hiệu ứng Skeleton khi tải dữ liệu, thông báo Toast rõ ràng, trạng thái trống (Empty State) thân thiện.

## 4. Tiêu chuẩn Bảo mật cao
- Không bao giờ viết cứng (hardcode) URL hoặc Key của Supabase trong code; bắt buộc gọi qua `import.meta.env.VITE_SUPABASE_URL` và `import.meta.env.VITE_SUPABASE_ANON_KEY`.
- Validate toàn bộ dữ liệu đầu vào (số lượng món > 0, chống spam gửi đơn liên tục trong 5 giây).
- Phân quyền chặt chẽ bằng Supabase Row Level Security (RLS): Khách vãng lai chỉ được TẠO đơn hàng mới và XEM đơn của bàn mình; chỉ tài khoản Admin/Nhân viên đăng nhập mới được XEM doanh thu, SỬA thực đơn, XÓA đơn và quản lý Thu - Chi.
