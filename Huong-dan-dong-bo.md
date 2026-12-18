# Bật đồng bộ iPhone · iPad · PC (Firebase)

Làm **một lần**, mất khoảng 10–15 phút. Nên làm trên **PC** cho dễ. Firebase miễn phí, không cần thẻ thanh toán.

> Trước khi bắt đầu: trên máy đang có dữ liệu (iPhone), vào ⚙︎ Cài đặt → **Tải file sao lưu** để chắc ăn.

---

## Bước 1 — Tạo dự án Firebase

1. Mở **https://console.firebase.google.com** và đăng nhập bằng tài khoản Google của thầy.
2. Bấm **Create a project** (Tạo dự án).
3. Đặt tên, ví dụ `music-studio` → **Continue**.
4. Màn hình hỏi Google Analytics: **tắt** đi (không cần) → **Create project** → đợi xong → **Continue**.

## Bước 2 — Lấy đoạn cấu hình (firebaseConfig)

1. Ở trang tổng quan dự án, bấm biểu tượng **`</>`** (Web).
2. App nickname: `Music Studio`. **Không** tick “Firebase Hosting”. Bấm **Register app**.
3. Firebase hiện một đoạn code. Thầy chỉ cần phần trông như sau, **copy nguyên đoạn này**:

```js
const firebaseConfig = {
  apiKey: "AIza....",
  authDomain: "music-studio-xxxx.firebaseapp.com",
  projectId: "music-studio-xxxx",
  storageBucket: "music-studio-xxxx.firebasestorage.app",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abcdef"
};
```

4. Bấm **Continue to console**.

## Bước 3 — Bật đăng nhập bằng Email

1. Menu bên trái: **Build → Authentication** → **Get started**.
2. Tab **Sign-in method** → chọn **Email/Password**.
3. Bật công tắc đầu tiên (**Email/Password**) → **Save**.

## Bước 4 — Tạo cơ sở dữ liệu Firestore

1. Menu bên trái: **Build → Firestore Database** → **Create database**.
2. Nếu được hỏi phiên bản (edition), chọn **Standard**.
3. Location: chọn **asia-southeast1 (Singapore)** cho gần Việt Nam → **Next**.
4. Chọn **Start in production mode** → **Create**.
5. Khi tạo xong, mở tab **Rules**, xoá hết nội dung cũ, dán đoạn dưới đây rồi bấm **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

Đoạn này đảm bảo **mỗi tài khoản chỉ đọc/ghi được dữ liệu của chính mình**.

## Bước 5 — Dán cấu hình vào GitHub

1. Mở repo của app trên GitHub → bấm vào file **`firebase-config.txt`**.
2. Bấm biểu tượng **bút chì ✏️** (Edit).
3. Xoá hết dòng chữ cũ, **dán đoạn firebaseConfig** đã copy ở Bước 2.
4. Bấm **Commit changes…** → **Commit changes**.
5. Đợi khoảng 1–2 phút để GitHub cập nhật.

> Đoạn cấu hình này **không phải mật khẩu** — Firebase thiết kế để nó nằm công khai trong web. Dữ liệu được bảo vệ bởi tài khoản đăng nhập và Rules ở Bước 4.

## Bước 6 — Bật đồng bộ trên máy đang có dữ liệu (iPhone)

1. Đóng hẳn app rồi mở lại.
2. Vào **⚙︎ Cài đặt** → mục **Đồng bộ iPhone · iPad · PC** → **Đăng nhập / Tạo tài khoản**.
3. Nhập email + mật khẩu (ít nhất 6 ký tự) → bấm **Tạo tài khoản mới**.
4. Đợi biểu tượng đám mây ở góc trên trang Tổng quan chuyển **màu xanh ✓ “Đã đồng bộ”**. Toàn bộ dữ liệu đã lên mạng.

## Bước 7 — Đăng nhập trên iPad và PC

1. Mở **đúng link GitHub của app** trên iPad / PC (iPad: Safari → Chia sẻ → **Thêm vào MH chính**).
2. Màn hình chào mừng có nút **Đăng nhập đồng bộ** → nhập **đúng email + mật khẩu** ở Bước 6 → **Đăng nhập**.
3. Dữ liệu tự tải về. Từ giờ ghi ở máy nào, các máy khác cũng thấy ngay.

---

## Biểu tượng đám mây ở góc trên

| Biểu tượng | Ý nghĩa |
|---|---|
| ☁️✓ xanh lá | Đã đồng bộ |
| 🔄 xanh dương | Đang đồng bộ |
| ☁️ vàng (gạch chéo) | Mất mạng — vẫn dùng bình thường, có mạng sẽ tự đồng bộ |
| ☁️ đỏ | Lỗi — bấm vào để xem lý do |
| ☁️ xám | Chưa bật / chưa đăng nhập |

## Câu hỏi thường gặp

- **Mất mạng có dùng được không?** Có. App vẫn ghi bình thường, có mạng lại sẽ tự đẩy lên.
- **Hai máy cùng sửa một mục?** Lần lưu sau cùng sẽ được giữ.
- **Quên mật khẩu?** Ở màn hình đăng nhập, nhập email rồi bấm **Quên mật khẩu?** — Firebase gửi email đặt lại.
- **Đổi điện thoại mới?** Chỉ cần mở link app và đăng nhập, dữ liệu về đủ.
- **Có tốn tiền không?** Gói miễn phí của Firebase dư sức cho một studio. Không cần nhập thẻ.
- **Vẫn nên sao lưu?** Thỉnh thoảng (1–2 tháng) tải file sao lưu cất vào iCloud cho chắc.

### (Tuỳ chọn) Chỉ cho phép email của thầy

Sau khi tạo tài khoản, có thể khoá Rules ở Bước 4 chỉ cho đúng email của thầy (thay `thay@gmail.com`):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid
        && request.auth.token.email == "thay@gmail.com";
    }
  }
}
```
