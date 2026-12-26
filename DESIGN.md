# LOOP 社区设计说明

现代简洁社区，域名暂沿用 https://maowo.duckdns.org ，品牌名改为 LOOP。

## 页面清单
- 首页：公告横幅、社区数据、版块筛选、搜索、最新/最热/点赞排序、帖子流
- 发现：版块入口、活动公告、热门标签
- 发帖：标题、正文、版块、标签、图片/视频链接或文件上传、草稿保存/载入/删除
- 帖子卡：点赞、评论、收藏、分享、关注、私信、举报、删除、浏览/分享数
- 私信：联系人、对话、发送、通知提醒
- 通知：点赞/评论/关注/私信通知、全部已读
- 个人主页：昵称/头像/简介编辑、帖子/获赞/关注/收藏统计、徽章、我的帖子、我的收藏
- 管理后台：数据统计、版块图表、公告/活动发布与删除、举报处理、帖子隐藏/恢复/删除、用户设为/取消管理员
- 登录注册：邮箱+密码注册/登录、邮箱验证码登录、退出
- 移动端：底部导航、单列布局、搜索收起

## 核心流程
1. 注册：邮箱+密码注册（Supabase 关闭 Confirm email 后直接登录）或邮箱验证码登录；首次登录自动建 profiles，站长邮箱自动 admin。
2. 发帖：填标题正文，选版块标签，附图/视频，违规词前端拦截，写入 posts；草稿写入 drafts。
3. 互动：点赞写 post_likes 并同步 posts.likes；评论写 comments；收藏写 bookmarks；关注写 follows；以上动作给作者写 notifications。
4. 私信：写 messages 并给接收方写 notifications；消息/通知页每30秒刷新。
5. 审核：用户举报写 reports；管理员在后台处理举报、隐藏/恢复/删除帖子。
6. 管理：管理员发布 announcements，查看统计与版块分布，调整用户 role。

## 数据库表（Supabase Postgres）
- profiles(id, email, nickname, bio, avatar, role, created_at)
- posts(id, content, title, board, tags[], media_url, media_type, status, author_id, author_email, likes, views, shares, created_at)
- comments(id, post_id, author_id, author_email, content, created_at)
- post_likes(post_id, user_id, created_at)
- bookmarks(post_id, user_id, created_at)
- follows(follower_id, following_email, created_at)
- notifications(id, user_email, type, title, body, is_read, created_at)
- messages(id, sender_email, receiver_email, content, is_read, created_at)
- reports(id, post_id, reporter_email, reason, status, created_at)
- announcements(id, title, body, type, created_at)
- drafts(id, user_id, title, body, board, tags, media_url, updated_at)
- Storage bucket: media（公开读，登录用户上传图片/视频，单文件前端限制20MB）

## API 清单（Supabase JS / PostgREST）
- Auth: signUp, signInWithPassword, signInWithOtp, verifyOtp, signOut, getSession
- GET posts/comments/profiles/announcements；POST posts；PATCH posts(likes/views/shares/status)；DELETE posts
- POST/DELETE post_likes, bookmarks, follows
- GET/POST comments
- GET/POST/PATCH notifications
- GET/POST messages
- POST reports；PATCH reports(status)
- GET/POST/DELETE announcements
- GET/POST/DELETE drafts
- UPSERT profiles；PATCH profiles(role)
- Storage upload media + getPublicUrl

## 技术栈
- 前端：单文件 HTML/CSS/JS，Supabase JS CDN，无构建步骤
- 托管：GitHub Pages + DuckDNS 域名 + HTTPS
- 后端：Supabase Auth / Postgres / Storage（免费版）
- 发信：Brevo/Mailjet 审核中，验证码登录待审核通过后可用；密码登录不依赖发信

## UI 说明
白底、深色文字、靛蓝到青色渐变点缀，大圆角卡片、轻阴影；桌面三栏（导航/内容/公告数据），移动端单列+底部导航；系统字体，信息密度适中。

## 安全说明
当前为快速上线版，RLS 策略较宽松（anon/authenticated 可读写业务表），管理后台前端按 role 限制。正式运营前应收紧 RLS：仅本人可改自己的帖子/资料/草稿，仅管理员可改 announcements/reports/role，私信仅收发双方可见。
