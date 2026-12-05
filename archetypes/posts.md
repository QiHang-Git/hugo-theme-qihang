+++
title = '{{ replace .File.ContentBaseName "-" " " | title }}'
date = '{{ .Date }}'
draft = true
tags = []
# 一句话摘要：列表页与 RSS 优先取这个字段；留空则自动截取正文摘要
description = ""
# 可选封面图：站内路径 /images/cover.png 或外链 https://...；不写则文章页不显示封面
cover = ""
# 是否显示目录（正文含二级/三级标题时自动生成）
toc = true
+++
