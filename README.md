# my-docs

《开源软件开发》实验七：GitHub Actions 自动部署静态文档。

使用 MkDocs + Material 主题编写课程技术文档，通过 GitHub Actions 在推送 main 分支后自动构建，并将 site 目录部署到 gh-pages 分支，由 GitHub Pages 对外提供访问。

## 目录结构

```
my-docs/
├── docs/
│   ├── index.md
│   ├── about.md
│   ├── guide.md
│   └── api.md
├── .github/workflows/deploy.yml
├── mkdocs.yml
└── README.md
```

## 本地预览

```bash
python -m pip install mkdocs-material
mkdocs serve
```

## 网站地址

部署完成后访问：https://<GitHub用户名>.github.io/my-docs/
