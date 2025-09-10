# 網站部署指南

## 📋 部署前準備清單

- ✅ 檔案已準備完成
- ✅ Git 儲存庫已初始化
- ✅ 初始提交已完成

## 🚀 步驟一：上傳至 GitHub

### 1. 建立 GitHub 儲存庫

1. 前往 [GitHub](https://github.com) 並登入
2. 點擊右上角的 "+" → "New repository"
3. 儲存庫名稱建議：`adam-portfolio` 或 `personal-website`
4. 設為 Public（讓 GitHub Pages 免費使用）
5. **不要** 勾選 "Add a README file"（我們已經有了）
6. 點擊 "Create repository"

### 2. 連接本地與遠端儲存庫

在專案資料夾中執行以下指令：

```bash
# 添加遠端儲存庫（替換為您的 GitHub 用戶名）
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git

# 推送至 GitHub
git branch -M main
git push -u origin main
```

### 3. 設定 GitHub Pages

1. 進入您的 GitHub 儲存庫
2. 點擊 "Settings" 標籤
3. 在左側選單找到 "Pages"
4. 在 "Source" 下選擇 "Deploy from a branch"
5. 選擇 "main" 分支和 "/ (root)" 資料夾
6. 點擊 "Save"
7. 等待 2-5 分鐘，您的網站將在 `https://YOUR_USERNAME.github.io/YOUR_REPOSITORY` 上線

## ⚡ 步驟二：部署至 Vercel（推薦）

Vercel 提供更快的部署和更好的性能。

### 1. 註冊 Vercel

1. 前往 [Vercel](https://vercel.com)
2. 使用 GitHub 帳號登入

### 2. 導入專案

1. 在 Vercel 儀表板點擊 "New Project"
2. 從 GitHub 選擇您的儲存庫
3. 專案設定：
   - **Framework Preset**: Other
   - **Root Directory**: ./
   - **Build Command**: 留空
   - **Output Directory**: ./
4. 點擊 "Deploy"

### 3. 設定自訂域名（可選）

1. 部署完成後，進入專案設定
2. 點擊 "Domains" 標籤
3. 添加您的自訂域名
4. 按照指示設定 DNS

## 🌐 步驟三：部署至 Netlify（替代方案）

### 方式一：拖拉部署

1. 前往 [Netlify](https://netlify.com)
2. 註冊/登入帳號
3. 將專案資料夾直接拖拉至 "Deploy manually" 區域
4. 等待部署完成

### 方式二：GitHub 連接

1. 點擊 "New site from Git"
2. 連接 GitHub 並選擇儲存庫
3. 部署設定：
   - **Build command**: 留空
   - **Publish directory**: ./
4. 點擊 "Deploy site"

## 🔧 部署後優化

### 1. 啟用 HTTPS

- GitHub Pages：自動啟用
- Vercel：自動啟用
- Netlify：自動啟用

### 2. 設定 CDN 和快取

所有平台都會自動處理 CDN 和靜態檔案快取。

### 3. 監控網站性能

推薦使用以下工具檢測網站性能：
- [Google PageSpeed Insights](https://pagespeed.web.dev/)
- [GTmetrix](https://gtmetrix.com/)
- [WebPageTest](https://www.webpagetest.org/)

## 📱 測試部署

部署完成後，請在以下環境測試：

- ✅ 桌面瀏覽器（Chrome, Firefox, Safari）
- ✅ 手機瀏覽器
- ✅ 平板裝置
- ✅ 不同網路環境

## 🚨 常見問題

### Q: 圖片無法顯示？
A: 確認圖片檔案路徑正確，且檔案已上傳至 GitHub。

### Q: 網站 404 錯誤？
A: 檢查 GitHub Pages 設定，確認分支和資料夾選擇正確。

### Q: 部署時間太長？
A: Vercel 通常最快（1-2分鐘），GitHub Pages 可能需要 5-10 分鐘。

### Q: 想要自訂域名？
A: 三個平台都支援自訂域名，Vercel 和 Netlify 設定較為簡單。

## 🔄 更新網站

當您想更新網站內容時：

```bash
# 修改檔案後
git add .
git commit -m "更新網站內容"
git push origin main
```

所有部署平台都會自動重新部署您的更新。

## 📞 需要幫助？

如果在部署過程中遇到問題，可以：

1. 查看平台官方文檔
2. 聯絡我：adam.snowboard@gmail.com
3. 檢查 GitHub repository 的 Actions 標籤查看錯誤訊息

---

祝您部署順利！🎉
