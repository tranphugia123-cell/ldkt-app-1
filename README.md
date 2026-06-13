# Lãnh Đạo Khai Tâm — Website thử thách 21 ngày

Bản này là app Next.js có Google OAuth, kiểm tra email học viên trong Google Sheet và ghi check-in/đánh giá workshop vào Google Sheet.

## 1. Cấu trúc Google Sheet

Tạo 3 sheet với đúng tên và header dòng 1:

### Participants
| email | name | team | role | status | note |
|---|---|---|---|---|---|
| hocvien@gmail.com | Nguyễn A | Marketing | learner | active | |
| trainer@gmail.com | Giảng viên | Trainer | trainer | active | |
| manager@gmail.com | Quản lý | L&D | manager | active | |

### Checkins
| timestamp | email | name | team | date | day | completed | journal | challenge |
|---|---|---|---|---|---|---|---|---|

### WorkshopEvals
| timestamp | email | name | workshop | content | trainer | interaction | application | liked | improve | commitment |
|---|---|---|---|---|---|---|---|---|---|---|

## 2. Google Cloud

1. Tạo Google Cloud Project.
2. Enable Google Sheets API.
3. Tạo OAuth Client ID loại Web application.
4. Authorized redirect URI local: `http://localhost:3000/api/auth/callback/google`.
5. Sau khi deploy Vercel, thêm redirect URI production: `https://ten-du-an.vercel.app/api/auth/callback/google`.
6. Tạo Service Account, tạo key JSON.
7. Share Google Sheet cho email service account với quyền Editor.

## 3. Chạy local

```bash
npm install
cp .env.example .env.local
npm run dev
```

Điền các biến trong `.env.local`.

## 4. Deploy Vercel

1. Đưa project lên GitHub.
2. Import repo vào Vercel.
3. Thêm Environment Variables giống `.env.example`.
4. Deploy.
5. Copy domain Vercel để cập nhật `NEXTAUTH_URL` và Google OAuth Authorized redirect URI.
6. Redeploy sau khi đổi biến môi trường.

## 5. Ghi chú bảo mật

- Không đưa `.env.local` lên GitHub.
- Không chia sẻ private key của service account.
- Chỉ email có trong sheet `Participants` và status khác `inactive` mới đăng nhập được.
