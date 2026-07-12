# Giffgaff 保号助手 - ggkeep

Giffgaff SIM 卡每 180 天需动账一次才能保号。本工具通过消耗约 130KB 数据流量（约 2-3 便士）触发计费，实现低成本保号。

---

## 📦 文件清单

| 文件 | 说明 |
|------|------|
| `index.html` | 保号网页 |
| `payload.txt` | 130KB 随机文件（用于消耗流量） |

---

## 🚀 一键部署到 GitHub Pages

### 第 1 步：创建 GitHub 仓库

1. 打开 https://github.com/new
2. **Repository name** 输入：`ggkeep`
3. **Public**（必须选 Public，免费版 GitHub Pages 不支持私有仓库）
4. 勾选 **Add a README file**（可选）
5. 点击 **Create repository**

### 第 2 步：上传文件

1. 进入新建的仓库 `ggkeep`
2. 点击 **Add file** → **Upload files**
3. 将 `index.html` 和 `payload.txt` 拖入上传区
4. 底部写提交信息如 `Initial commit`
5. 点击 **Commit changes**

### 第 3 步：开启 GitHub Pages

1. 仓库页面点击 **Settings**
2. 左侧菜单找到 **Pages**
3. **Source** 选择 **Deploy from a branch**
4. **Branch** 选择 `main`，目录选 `/ (root)`
5. 点击 **Save**
6. 等待 1-2 分钟
7. 访问：`https://你的GitHub用户名.github.io/ggkeep/`

> 如果你的 GitHub 用户名是 `abc`，地址就是 `https://abc.github.io/ggkeep/`

---

## 📱 手机端使用步骤

### 准备
1. 插入 Giffgaff SIM 卡
2. **关闭 Wi-Fi**
3. 设置 **禁止其他 App 使用移动数据**（仅允许浏览器）

### 执行
1. 打开移动数据
2. 用浏览器打开 `https://你的用户名.github.io/ggkeep/`
3. 点击 **🚀 开始保号**
4. 等待显示 ✅ **保号成功**

### 验证
1. 立即关闭移动数据
2. 拨打 `*100#` 查询余额，确认扣费

---

## ⚠️ 重要提醒

**保号频率**：每 3-4 个月操作一次即可（官方要求每 6 个月至少使用一次）

**关闭后台数据**：操作前务必关闭其他 App 的移动数据权限，否则微信、系统更新等可能偷跑几十 MB 流量

**操作后关数据**：保号成功后立即关闭移动数据

---

## 🔄 配合域名使用（可选）

如果你有域名，可以在 Cloudflare DNS 中将域名 CNAME 到 `你的用户名.github.io`（开启代理），即可通过你的域名访问。
