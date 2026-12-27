# Software Research Lab

**Software System Deconstruction & Technical Research Cases**

软件系统拆解与技术研究案例库。把开源项目的结构分析、核心模块阅读、本机运行验证与技术判断整理成可持续更新的在线文档，而不是一次性的汇报材料。

- 网站地址：<https://alicecee.github.io/software-system-deconstruction/>
- 仓库地址：<https://github.com/Alicecee/software-system-deconstruction>
- 技术形态：纯 HTML + CSS + Markdown，无前端框架、无构建步骤、无外部依赖。

---

## 1. 页面结构

```text
software-system-deconstruction/
├── index.html              首页：定位、六段分析框架、工作方式、案例入口
├── README.md               本说明（部署、维护与写作约定）
├── assets/
│   └── style.css           全站样式（纸白底、墨黑字、单一强调色 #1E4FA8）
└── cases/
    ├── index.html          案例库索引：按编号累积的案例列表
    └── template.html       CASE 000 空白案例模板
```

发布时，仓库根目录即网站根目录；`index.html` 为首页入口。

---

## 2. 本地预览

无需安装任何依赖，在仓库根目录启动一个静态文件服务即可：

```bash
python -m http.server 8000
```

浏览器打开 <http://localhost:8000/>。直接双击 `index.html` 也能浏览，但建议用本地服务器，保证相对路径行为与线上一致。

---

## 3. 发布方式（GitHub Pages）

本站通过 GitHub Pages 的「分支部署」发布：

| 配置项 | 值 |
|---|---|
| Source | Deploy from a branch |
| Branch | `main` |
| Folder | `/(root)` |

发布配置保存在仓库 `Settings → Pages` 中。推送到 `main` 分支后，GitHub Pages 会自动重新构建并发布，通常一到两分钟生效；部署状态可在仓库的 `Actions` 页面（`pages build and deployment`）查看。

不需要 GitHub Actions 工作流，也不需要自定义域名或 CNAME 文件。

---

## 4. 六段案例结构

每个案例都按同一套结构写作，首页与模板页保持一致：

| 编号 | 中文标题 | 英文标签 | 回答的问题 |
|---|---|---|---|
| 01 | 项目总览 | Project Overview | 它是什么、来自哪里、版本与许可证、如何进入 |
| 02 | 系统架构 | Architecture Mapping | 仓库与模块如何组织、数据如何流动、依赖边界在哪 |
| 03 | 核心模块 | Module Analysis | 关键模块的职责、入口与代码位置 |
| 04 | 运行验证 | Runtime Validation | 在本机如何运行、实际输出是什么、哪些没有跑通 |
| 05 | 技术文档与评估 | Documentation & Technical Assessment | 如何复现、能力边界、工程取舍与研究关联 |
| 06 | 证据与参考资料 | Evidence & References | 仓库、论文、文档、本地证据与修订记录 |

---

## 5. 新增一个案例

1. 复制 `cases/template.html` 为 `cases/case-001-xxx.html`（编号连续递增，文件名只用小写字母、数字与连字符）。
2. 替换页面标题、元信息（版本 / 提交、仓库、许可证、日期、状态）与六节正文，删除模板使用说明与占位块。
3. 如果新增图片，放到 `assets/` 下（例如 `assets/case-001-arch.png`），使用相对路径引用。
4. 在 `cases/index.html` 的案例列表中增加一条，把对应规划条目的状态改为「已发布」，并链接到新页面。
5. 视需要在 `index.html` 的案例入口处补充最新案例链接。
6. 提交并推送到 `main`：

```bash
git add .
git commit -m "Add CASE 001: <项目名>"
git push origin main
```

7. 等待 Pages 自动部署完成，打开线上页面核对布局与链接。

---

## 6. 写作与公开边界

- **证据优先**：结论需能追溯到代码位置（如 `path/to/file.py:120-168`）或本机运行日志；没有实际运行过的内容不要写成“已验证”。
- **区分三类陈述**：事实（代码与运行输出）、判断（分析意见）、计划（后续工作）分开表述。
- **如实记录失败**：无法运行、依赖受限或结果异常时，写明环境、命令、报错与影响范围。
- **公开页面即公开信息**：GitHub Pages 站点对互联网公开。不要放入内部路径、账号、密钥、未公开项目资料或受版权保护的全文；确需展示的截图与日志先做脱敏。
- **保持轻量**：不引入前端框架和构建工具；样式集中在 `assets/style.css`，页面只使用语义化 HTML。

---

## 7. 许可与致谢

本仓库中的站点代码与原创文字可用于个人学术记录与展示。各案例引用的第三方项目源码、文档与论文归其原作者所有，引用时保留出处与许可证信息。
