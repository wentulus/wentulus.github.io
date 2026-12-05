---
layout: post
title: "我的第一篇文章"
date: 2026-12-05 10:00:00 +0800
categories: blog
---

# 如何向站点添加新文章

0. 在 GitHub 上，导航到站点的仓库。
1. 导航到站点的发布来源。 有关详细信息，请参阅“为您的 GitHub Pages 网站配置发布源”。
2. 导航到 _posts 目录。
3. 创建名为 YYYY-MM-DD-NAME-OF-POST.md 的新文件，将 YYYY-MM-DD 替换为帖子的日期，将 NAME-OF-POST 替换为帖子的名称。
4. 在文件顶部添加以下 YAML 前页，包括用引号括起来的帖子标题、帖子的日期和时间（格式为 YYYY-MM-DD hh:mm:ss -0000），以及任意数量的帖子类别。
```
layout: post
title: "POST-TITLE"
date: YYYY-MM-DD hh:mm:ss -0000
categories: CATEGORY-1 CATEGORY-2
```

6. 在前页下方，为帖子添加内容。
7. 单击“提交更改...”
8. 在“提交消息”字段中，输入简短、有意义的提交消息，以描述对文件的更改。 您可以在提交消息中将提交归于多个作者。 有关详细信息，请参阅“创建包含多个作者的提交或代表某个组织创建提交”。
