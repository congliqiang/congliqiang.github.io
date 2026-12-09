# congliqiang.github.io

个人博客的源码。Hugo + [PaperMod](https://github.com/adityatelange/hugo-PaperMod)，推送到 `main` 后由 GitHub Actions 自动发布到 <https://congliqiang.github.io/>。

## 本地预览

```bash
hugo server -D
```

打开 <http://localhost:1313/>。`-D` 表示连草稿一起预览。

## 写一篇新文章

```bash
hugo new posts/my-post.md
```

会在 `content/posts/` 下生成一个文件，默认是草稿（`draft: true`），不会被发布。写完把 `draft` 改成 `false` 再推送。

front matter 的约定：

| 字段 | 说明 |
| --- | --- |
| `title` | 标题 |
| `date` / `lastmod` | 发布日期、最后修改日期 |
| `slug` | ASCII，决定文章地址 `/posts/<slug>/` |
| `summary` | 列表页显示的摘要 |
| `tags` | 具体技术，小写，如 `redis`、`go` |
| `categories` | 所属专栏，小写，如 `redis`、`payment` |
| `draft` | `true` 时不发布 |

## 新开一个专栏

1. 在 `content/categories/<slug>/_index.md` 建一个文件，`title` 写专栏的中文名。可以照抄 `content/categories/redis/_index.md`。
2. 在[专栏与选题](https://congliqiang.github.io/roadmap/)页（`content/roadmap/index.md`）加上这个专栏和打算写的主题。

## 目录结构

- `content/posts/`：文章
- `content/about/`、`content/roadmap/`：关于页、专栏与选题页
- `assets/`：需要 Hugo 处理的图片（头像）
- `static/`：原样发布的文件（文章配图放在 `static/img/`）
- `themes/PaperMod/`：主题，直接提交在仓库里。取自上游默认分支的提交 `1181196`；升级时用上游新版本的文件整体替换这个目录
- `.github/workflows/pages.yml`：发布工作流
