# 飞书课程报告自动生成系统

## 项目简介

本项目自动从飞书多维表格读取课程数据，生成精美的 HTML 课后学习报告，并部署到 GitHub Pages。飞书表格中每条记录会自动回填报告链接，点击即可查看。

报告支持三种语言：简体中文、繁体中文、英文（由飞书表格的【語言】字段控制）。

## 依赖

- Python 3.11+
- requests >= 2.31.0

无需其他依赖，GitHub Actions 环境会自动安装。

## 文件结构

```
├── generate.py              # 核心脚本：读取飞书数据并生成 HTML 报告
├── generate_report_links.py # 回填报告链接到飞书表格
├── requirements.txt         # Python 依赖列表
├── .github/workflows/
│   └── generate.yml         # GitHub Actions 定时任务配置
└── reports/                 # 生成的 HTML 报告目录（自动创建）
```

## 安装部署

### 第一步：创建 GitHub 仓库

1. 在 GitHub 新建仓库，命名为 `kechengbaogao`（或其他名称）
2. 将本项目代码推送到仓库：
   ```bash
   git init
   git add .
   git commit -m "initial commit"
   git remote add origin https://github.com/你的用户名/kechengbaogao.git
   git push -u origin main
   ```

### 第二步：配置 GitHub Pages

1. 进入仓库 Settings → Pages
2. Source 选择 `gh-pages` 分支，目录选 `/ (root)`
3. 保存后等待部署完成，访问地址为：`https://你的用户名.github.io/kechengbaogao/`

### 第三步：配置飞书应用

1. 登录飞书开放平台：https://open.feishu.cn/
2. 创建企业自建应用，获取 **App ID** 和 **App Secret**
3. 在应用权限中开通：
   - `bitable:record:read` - 读取多维表格记录
   - `bitable:record:write` - 写入多维表格记录
4. 发布应用版本，等待管理员审批通过

### 第四步：获取多维表格信息

1. 打开目标多维表格
2. 从 URL 中提取信息：
   ```
   https://xxx.feishu.cn/base/DOK5bKaDtaJAnpsp3UZcuibRnFf?table=tblfigiNW09OkXU9
                              ↑ App Token          ↑ Table ID
   ```
3. 记录 `App Token` 和 `Table ID`

### 第五步：配置 GitHub Secrets

进入仓库 Settings → Secrets and variables → Actions，添加以下 secrets：

| 名称 | 说明 |
|------|------|
| `FEISHU_APP_ID` | 飞书应用 App ID |
| `FEISHU_APP_SECRET` | 飞书应用 App Secret |

### 第六步：修改代码配置

编辑 `generate.py`，修改以下常量：

```python
BITABLE_APP_TOKEN = '你的多维表格AppToken'
TABLE_ID = '你的表格TableID'
```

编辑 `generate_report_links.py`，修改报告基础 URL：

```python
REPORT_BASE_URL = 'https://你的用户名.github.io/仓库名'
```

### 第七步：启用 GitHub Actions

仓库默认会启用 Actions。如被禁用：
1. 进入 Actions 页面
2. 点击 "I understand my workflows, go ahead and enable them"

### 第八步：测试运行

1. 进入 Actions → Generate Reports
2. 点击 "Run workflow" → "Run workflow"
3. 等待 1-2 分钟完成
4. 查看飞书表格，确认链接已回填

## 工作流程

```
┌─────────────────┐
│  飞书多维表格    │  ← 存储课程数据（学生姓名、课程名、时间、知识点等）
└─────────────────┘
        │
        ▼ (API 拉取)
┌─────────────────┐
│   generate.py   │  ← 生成 HTML 报告文件
└─────────────────┘
        │
        ▼ (写入)
┌─────────────────┐
│   reports/      │  ← 存放 HTML 文件：{record_id}.html
└─────────────────┘
        │
        ▼ (部署)
┌─────────────────┐
│  GitHub Pages   │  ← 公开访问：https://xxx.github.io/xxx/{record_id}.html
└─────────────────┘
        │
        ▼ (回填链接)
┌─────────────────┐
│ generate_report │  ← 把链接写回飞书表格的链接字段
│   _links.py     │
└─────────────────┘
```

### 触发时机

- **自动触发**：每 15 分钟 GitHub Actions 定时检查（可修改 cron 配置）
- **手动触发**：在 Actions 页面点击 "Run workflow"

### 判断逻辑

一条记录会被生成报告，需满足以下条件：
- 有【學生姓名】
- 有【課程名稱】
- 有【上課時間】
- 有【本节课核心】

## 飞书表格字段说明

| 字段名 | 说明 | 必填 |
|--------|------|------|
| 學生姓名 | 学生姓名 | 是 |
| 課程名稱 | 课程名称 | 是 |
| 上課時間 | 上课时间 | 是 |
| 本节课核心 | 本节课核心知识点 | 是 |
| 答题正确率 | 答题正确率（百分比） | 否 |
| 答题情况评价 / 成长寄语 | 答题评价文字 | 否 |
| 知识点详情 | 知识点标签（逗号分隔） | 否 |
| 高光视频 | 精彩视频链接 | 否 |
| 高光视频分析 | 视频分析文字 | 否 |
| 主講老師 | 主讲老师姓名 | 否 |
| 老师点评 | 老师点评文字 | 否 |
| 下节课预告 | 下节课预告内容 | 否 |
| 下节课预习建议 | 预习建议（多条用换行分隔） | 否 |
| 語言 | 报告语言：zh-CN/zh-TW/en | 否（默认简体） |

## 自定义配置

### 修改定时频率

编辑 `.github/workflows/generate.yml`：

```yaml
on:
  schedule:
    - cron: '*/15 * * * *'  # 每15分钟
```

常用配置：
- `*/5 * * * *` - 每5分钟
- `0 * * * *` - 每小时
- `0 9 * * *` - 每天9点

### 修改报告样式

编辑 `generate.py` 中的 HTML 模板和 Tailwind CSS 配置。

### 本地测试

```bash
pip install requests
python generate.py
```

生成的 HTML 文件在 `reports/` 目录，可直接用浏览器打开查看。

### 测试英文报告

```bash
python preview_en.py
```

会生成 `preview_en.html`，展示英文版效果。

## 常见问题

### Q: Actions 运行了但飞书没链接？

检查：
1. `generate_report_links.py` 中的 `REPORT_BASE_URL` 是否正确
2. 飞书应用是否有写入权限
3. 飞书表格是否有链接字段（需提前创建一个"链接"类型字段）

### Q: 报告显示"暂无数据"？

检查飞书表格字段名是否匹配。字段名必须在 `generate.py` 的映射中存在。

### Q: 定时任务不运行？

GitHub 对公开仓库的定时任务有激活要求：
1. 仓库必须有最近的活动（提交、Issue 等）
2. 首次需手动触发一次 workflow
3. 超过60天无活动会被暂停

解决方法：手动触发一次，或改用飞书按钮 + Cloudflare Worker 即时触发（见 `worker.js`）。

### Q: 如何部署到公司服务器？

参见 `DEPLOY.md` 文档。

## 技术栈

- **后端**：Python + requests（飞书 API）
- **前端**：HTML + Tailwind CSS CDN + JavaScript
- **部署**：GitHub Actions + GitHub Pages
- **国际化**：前端 JavaScript i18n 映射