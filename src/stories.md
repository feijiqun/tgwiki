---
title: 动态功能
description: 用户可以拍摄或选择一张图或一段视频发布到动态（Stories），其他用户可以点赞、评论、转发。本文介绍了Telegram如何发布动态，以及Telegram频道、群组如何开启动态。
head:
  - - meta
    - name: keywords
      content: Telegram动态功能,Telegram动态,Telegram发布动态,Telegram频道动态,TG动态功能,TG动态,TG发布动态,TG频道动态,电报动态功能,电报动态,电报发布动态,电报频道动态
---

## 发布动态

- 可拍摄或选择一张图或一段视频（单条视频最长`60`秒，更长的视频会自动拆分成多条动态）
- 支持一次选择多张图片或多段视频批量发布（[官方博客](https://telegram.org/blog/gift-marketplace-and-more)）
- 可选加上一段文字说明
- 可使用用户名@其他人
- 可归档和取消归档，或保留在个人主页上
- 可设置查看权限，如仅限联系人查看等
- 可转发和分享动态
- 手机端才能发布动态，PC端只能查看
- 非Premium用户发布动态的数量有限制，部分地区可能需要订阅Telegram Premium才能发布动态，具体以应用内提示为准。
- 可将动态整理成相册，在个人主页分类展示（[官方博客](https://telegram.org/blog/post-search-story-albums-and-more)）
- 支持直播动态（Live Stories），观众可在直播中实时评论，开启动态功能的频道和群组也可以直播（[官方博客](https://telegram.org/blog/live-stories-gift-auctions)）

::: details 操作演示

![tfa-stories.jpg](https://cdn.jsdelivr.net/gh/feijiqun/images/tfa/stories.jpg)

:::

## 查看动态

- 可在界面上方看到（仅限）联系人已发布的动态
- 个人主页可看到已发布的动态和已归档的动态
- 可隐藏某个人的动态
- 不能直接隐藏全部人的动态（可删了全部联系人或一个个隐藏）
- 可回复动态，但是是私聊回复
- 如果你已更新新版，但没看到任何动态，说明你的联系人没有人发动态

::: tip

官方客户端不支持隐藏由`Telegram`发布的动态，如需隐藏请使用 [第三方客户端](./thirdparty.html) 。

:::

## Premium专享功能

- 优先显示
- 隐身模式（每3个小时可以使用一次，开启后会清除过去`5`分钟的浏览记录，并在接下来`25`分钟内匿名浏览）
- 永久查看记录
- 自定义动态到期时间
- 保存其他人未保护的动态
- 更长的说明文字
- 文字说明可放链接和更多格式（非Premium用户不能放）
- 可发布更多动态（非Premium用户的发布数量限制更严格，具体以应用内提示为准）

## 频道动态/群组动态

在新版的Telegram中，Telegram已经支持频道/群组发布动态。开启条件如下：

- 需要助推，助推链接的格式是`你的频道/群组链接`+`?boost`，也可以使用`https://t.me/boost/`+`你的频道/群组用户名`
- 仅订阅Telegram Premium的用户可以助推
- 频道（或群组）管理员可以在`频道`（或`群组`）->`更多`->`统计数据`->`助推`中查看频道的助推详情

::: info

有关频道/群组助推，请参阅 [此处](./boost.html) 。

:::

