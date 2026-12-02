# C++ 模板：完整指南 · 中文译注

《C++ Templates: The Complete Guide》（第 2 版，David Vandevoorde、Nicolai M. Josuttis、Douglas Gregor 著）的中文译注。

- **正文**：28 章
- **附录**：A–E（单一定义规则、值类别、重载解析、标准类型工具、概念）
- **规模**：约 26.9 万汉字，195 节，10 幅插图，9 张表格
- **术语表**：598 条，见 [data/glossary.tsv](data/glossary.tsv)

## 阅读

已构建的静态站点在 [site/index.html](site/index.html)，可直接用浏览器打开；也可以启动一个本地服务器：

```bash
python3 -m http.server 8000 -d site
```

然后访问 http://localhost:8000/ 。

## 目录结构

```text
c1.md … c28.md        各章译稿
appA.md … appE.md     附录译稿
images/               插图（ch18、ch21、ch27、appB、appD）
data/glossary.tsv     全书术语表
book.yml              卷与章的注册表
mkdocs.yml            站点配置
docs/                 站点源（章节页由 build_site.py 生成）
site/                 已构建的静态站点
overrides/            Material 主题覆写
scripts/
  build_site.py       由 cN.md 生成 docs/ 章节页、目录、术语表与导航
  check_links.py      检查站内链接与锚点
requirements.txt      构建依赖
```

## 重新构建

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python scripts/build_site.py
.venv/bin/python -m mkdocs build --strict
.venv/bin/python scripts/check_links.py
```

## 发布到 GitHub Pages

仓库：<https://github.com/juanniaoxx/Cpp_Templates-Chinese-Version>
站点：<https://juanniaoxx.github.io/Cpp_Templates-Chinese-Version/>

工作流在 [.github/workflows/deploy.yml](.github/workflows/deploy.yml)：推送到 `main` 后自动执行
`build_site.py` → `mkdocs build --strict` → `check_links.py` → 上传 `site/`。

首次发布前需要：

1. 仓库 Settings → Pages → Source 选择 **GitHub Actions**。
2. 推送到 `main`。

`site_url` 已设为上述 Pages 地址；如果仓库改名，需要同步修改 [mkdocs.yml](mkdocs.yml) 与 [book.yml](book.yml)。

质量闸门：`mkdocs build --strict` 退出码 0；`check_links.py` 报告缺失链接 0、缺失锚点 0。

## 说明

译文仅供学习交流，不得用于商业用途；原书版权归原作者与 Addison-Wesley 所有。