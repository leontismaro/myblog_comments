# myblog_comments

这是一个用于承载博客评论的仓库。

本仓库不用于存放博客源码，而是专门配合 `giscus` 和 GitHub Discussions 使用，为博客文章提供评论功能。

## 用途

- 作为 `giscus` 的评论数据仓库
- 使用 GitHub Discussions 保存文章评论
- 让博客评论与博客源码仓库分离

## 对应博客

该评论仓库服务于我的 Hugo 博客站点。

博客使用：

- Hugo
- `hugo-theme-stack`
- `giscus`
- GitHub Discussions

## 工作方式

当访客在博客文章页面发表评论时，评论内容不会写入博客源码仓库，而是映射到本仓库的 GitHub Discussions 分类中。

每篇博客文章通常会对应一条 Discussion 主题。

## 说明

- 本仓库主要用于评论系统，不作为通用开发仓库使用
- 请勿在本仓库中提交与评论系统无关的代码
- 评论内容与管理依赖 GitHub Discussions 和 `giscus` 配置

## Related

- Blog source repository: `leontismaro/mybolg`
- Comment repository: `leontismaro/myblog_comments`
