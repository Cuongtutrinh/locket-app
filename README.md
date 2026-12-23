# Locket Clone

Ứng dụng web chia sẻ ảnh lấy cảm hứng từ Locket: chụp hoặc tải ảnh lên, thêm chú thích, chấm sao và xem ảnh mới theo thời gian thực. Dự án học tập, không liên kết với Locket.

## Tính năng

- Chụp ảnh bằng camera trước hoặc sau, hoặc tải ảnh từ máy.
- Thêm chú thích và đánh giá 1–5 sao trước khi đăng.
- Thư viện ảnh tự cập nhật nhờ Supabase Realtime.
- Xem chi tiết và xóa ảnh.

## Công nghệ

JavaScript thuần, Vite và Supabase (Postgres, Storage, Realtime).

## Chạy dự án

1. Tạo project Supabase, gồm bucket `locket-media` và bảng `media` với các cột `id`, `url`, `type`, `comment`, `rating`, `device_id`, `created_at`.
2. Chạy:

```bash
git clone https://github.com/Cuongtutrinh/locket-app.git
cd locket-app
cp .env.example .env   # điền URL và anon key
npm install
npm run dev
```

## Bảo mật

Anon key của Supabase luôn hiển thị phía trình duyệt, nên quyền đọc, ghi và xóa phải được giới hạn bằng Row Level Security trên bảng `media` và bucket `locket-media`.
