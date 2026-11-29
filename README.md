# Aurora Vitals — Public Pages (`health-care-pages`)

**Aurora Vitals** 的 GitHub Pages 静态产品介绍、隐私政策与支持站点（默认分支 `main`）：

- **产品主页**：[`https://atalia.github.io/health-care-pages/`](https://atalia.github.io/health-care-pages/)
- **隐私政策**：[`https://atalia.github.io/health-care-pages/privacy/`](https://atalia.github.io/health-care-pages/privacy/)
- **用户支持**：[`https://atalia.github.io/health-care-pages/support/`](https://atalia.github.io/health-care-pages/support/)

---

## 1. 目录结构

```text
.
├── index.html          # 产品概览与 App Store 下载入口
├── privacy/index.html  # 隐私政策页面（与主仓 docs/release/privacy-policy.md 对齐）
├── support/index.html  # 用户支持与常见问题页面（与主仓 docs/release/support.md 对齐）
├── styles.css          # 全站共享样式表
└── assets/             # 页面实际引用的图标、Open Graph 分享图与预览图
```

---

## 2. 品牌与主仓同步契约

1. **唯一品牌与联系邮箱**：对外产品名固定使用 **`Aurora Vitals`**（严禁出现旧名或医疗承诺表述）；隐私与支持联系邮箱固定为 `warezhao@gmail.com`。
2. **与主仓严格同步**：更新 [`health-care`](https://github.com/atalia/health-care) 中的 `docs/release/privacy-policy.md`、`docs/release/support.md` 或 `project.yml`（如 HealthKit 只读类型、本机处理边界、WorkoutKit 预览移交、导出结构）时，必须同步更新本仓库的 `privacy/index.html` 与 `support/index.html`。
3. **精简静态资源**：`assets/` 仅保留被 HTML/CSS 实际引用的静态资源，禁止提交未引用草稿图或临时截图。

---

## 3. 本地预览与发布工作流

```bash
# 本地启动静态预览服务（访问 http://localhost:8000）
python3 -m http.server 8000
```

- 严禁直接在 `main` 分支上提交代码；请基于 `origin/main` 在独立分支或外部 `git worktree` 中修改并通过 Pull Request 合入 `main` 自动发布。
