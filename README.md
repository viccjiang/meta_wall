# MetaWall API

社群動態牆的後端 API，提供註冊登入、發文、按讚、留言、追蹤與圖片上傳。

- **前端 repo**：[viccjiang/meta-wall-frontend](https://github.com/viccjiang/meta-wall-frontend)（Nuxt 4）
- **線上網站**：[meta-wall-frontend.vercel.app](https://meta-wall-frontend.vercel.app)

後端閒置後會休眠，網站第一次開啟約需等待 20 到 30 秒。

## 技術

| 用途 | 技術 |
|------|------|
| 伺服器 | Node.js 24、Express 4 |
| 資料庫 | MongoDB、Mongoose 6 |
| 登入驗證 | JWT、bcryptjs |
| 圖片上傳 | Multer、Firebase Storage、Imgur |
| API 文件 | swagger-autogen、Swagger UI |

2026 年的套件升級與漏洞修補由 Claude Code 協助完成。

## 主要 API

需要登入的路由，請在 header 帶上 `Authorization: Bearer <token>`，token 由註冊或登入取得。完整清單可在[本機啟動](#本機執行)後從 Swagger 文件查看。

### 使用者

| 方法 | 路徑 | 說明 | 需登入 |
|------|------|------|:---:|
| POST | `/users/sign_up` | 註冊 | |
| POST | `/users/sign_in` | 登入 | |
| GET | `/users/profile` | 取得個人資料 | ✓ |
| PATCH | `/users/profile` | 更新暱稱、性別、大頭照 | ✓ |
| POST | `/users/updatePassword` | 更新密碼 | ✓ |
| POST | `/users/:id/follow` | 追蹤使用者 | ✓ |
| DELETE | `/users/:id/unfollow` | 取消追蹤 | ✓ |
| GET | `/users/following` | 我的追蹤名單 | ✓ |
| GET | `/users/getLikeList` | 我按讚的貼文 | ✓ |

### 貼文

| 方法 | 路徑 | 說明 | 需登入 |
|------|------|------|:---:|
| GET | `/posts` | 貼文列表，`q` 搜尋內容，`timeSort=asc` 由舊到新 | |
| GET | `/posts/:id` | 單一貼文 | |
| GET | `/posts/user/:id/posts` | 某位使用者的貼文 | |
| POST | `/posts` | 新增貼文 | ✓ |
| PATCH | `/posts/:id` | 修改貼文 | ✓ |
| DELETE | `/posts/:id` | 刪除貼文 | ✓ |
| POST | `/posts/:id/likes` | 按讚 | ✓ |
| DELETE | `/posts/:id/likes` | 取消讚 | ✓ |
| POST | `/posts/:id/comment` | 新增留言 | ✓ |
| DELETE | `/posts/comment/:commentId` | 刪除留言 | ✓ |

### 圖片上傳

限 jpg、jpeg、png，大小 2MB 以內。

| 方法 | 路徑 | 說明 | 需登入 |
|------|------|------|:---:|
| POST | `/upload` | 上傳到 Imgur，圖片需為 1:1 | ✓ |
| POST | `/upload/file` | 上傳到 Firebase Storage | ✓ |

## 本機執行

需要 Node.js 24、一個 MongoDB 資料庫，以及 Firebase 專案的服務帳戶金鑰。

```bash
git clone https://github.com/viccjiang/meta_wall.git
cd meta_wall
npm install
cp example.env config.env   # 填入自己的設定
npm start                   # http://localhost:3005
```

啟動後可在 `http://localhost:3005/api-doc/` 看 API 文件。文件頁的「Try it out」和 repo 裡的 Postman collection 預設都會呼叫線上環境，要測本機請先改網址。

### 環境變數

設定檔是 `config.env`，不會進版控。

| 變數 | 用途 |
|------|------|
| `DATABASE`、`DATABASE_PASSWORD` | MongoDB 連線字串與密碼，字串中的 `<password>` 會在啟動時換成密碼 |
| `JWT_SECRET`、`JWT_EXPIRES_DAY` | JWT 簽章密鑰與有效期限 |
| `FIREBASE_TYPE`、`FIREBASE_PROJECT_ID`、`FIREBASE_PRIVATE_KEY_ID`、`FIREBASE_PRIVATE_KEY`、`FIREBASE_CLIENT_EMAIL`、`FIREBASE_CLIENT_ID`、`FIREBASE_AUTH_URI`、`FIREBASE_TOKEN_URI`、`FIREBASE_AUTH_PROVIDER_X509_CERT_URL`、`FIREBASE_CLIENT_X509_CERT_URL` | Firebase 服務帳戶，對應金鑰 JSON 的欄位 |
| `IMGUR_CLIENTID`、`IMGUR_CLIENT_SECRET`、`IMGUR_REFRESH_TOKEN`、`IMGUR_ALBUM_ID` | Imgur 上傳，只有 `POST /upload` 會用到；`example.env` 沒有列出，需自行加上 |
| `PORT` | 選填，預設 3005 |

`DATABASE` 與 Firebase 的專案 ID、私鑰、client email 缺少任何一個，伺服器都無法啟動。

## 專案結構

```
app.js         Express 設定、404 與全域錯誤處理
routes/        users、posts、upload 路由
models/        使用者、貼文、留言的 Mongoose schema
service/       JWT 驗證、錯誤處理、上傳限制、Firebase 設定
connections/   MongoDB 連線
swagger.js     產生 API 文件（npm run swagger）
```
