[README.md](https://github.com/user-attachments/files/27043976/README.md)
# AI Hues - 创新点扫描 Demo

## 在线预览

部署后访问：`https://你的用户名.github.io/ai-hues-demo`

## 本地预览

直接在浏览器中打开 `index.html` 即可。

## 部署到 GitHub Pages 步骤

### 方法一：GitHub Web 界面（推荐，5分钟）

1. **Fork 或创建仓库**
   - 访问 [github.com/new](https://github.com/new)
   - Repository name 填 `ai-hues-demo`
   - 选择 **Public**
   - 勾选 **Add a README file**
   - 点击 **Create repository**

2. **上传文件**
   - 在新仓库页面，点击 **Add file** → **Upload files**
   - 将 `index.html` 拖入上传区域
   - 点击 **Commit changes**

3. **开启 GitHub Pages**
   - 进入仓库 **Settings** 标签
   - 左侧菜单点击 **Pages**
   - Source 选择 **Deploy from a branch**
   - Branch 选择 **main** / **master**，文件夹选 **/(root)**
   - 点击 **Save**

4. **等待部署**
   - 约 1-2 分钟后，访问 `https://你的用户名.github.io/ai-hues-demo`
   - 在 Settings → Pages 中可看到绿色提示和链接

### 方法二：Git 命令行

```bash
# 1. 克隆仓库（或创建新仓库）
git clone https://github.com/你的用户名/ai-hues-demo.git
cd ai-hues-demo

# 2. 放入 index.html，然后提交
git add index.html
git commit -m "Add AI Hues demo"
git push origin main

# 3. 在 GitHub 仓库 Settings → Pages 中开启即可
```

### 方法三：使用 GitHub Desktop

1. 下载 [GitHub Desktop](https://desktop.github.com/)
2. 克隆仓库到本地
3. 将 `index.html` 放入文件夹
4. 填写提交信息，点击 **Commit to main** → **Push origin**
5. 在 GitHub 网页开启 Pages

## 自定义域名（可选）

1. 在仓库根目录创建 `CNAME` 文件，内容为你的域名，如：
   ```
   demo.aihues.com
   ```
2. 在你的域名 DNS 服务商添加 CNAME 记录，指向 `你的用户名.github.io`
3. 在 Settings → Pages 中确认 Custom domain 已生效

## 文件说明

| 文件 | 说明 |
|:---|:---|
| `index.html` | 完整单页应用，包含所有 CSS/JS（无外部依赖，除 CDN） |

## 技术栈

- **Tailwind CSS**（CDN）- 样式
- **Chart.js**（CDN）- 雷达图
- **Lucide Icons**（CDN）- 图标
- **原生 JavaScript** - 交互逻辑

无需构建，纯静态文件，GitHub Pages 完美支持。

## 演示数据

当前为前端模拟数据，输入主题后会随机生成六维分数和创新建议。

后续可接入 Kimi API 实现真实分析。
