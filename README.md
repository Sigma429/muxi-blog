# muxi-blog

木犀的个人博客与作品集站点（域名根）。产品站（漫游 · 互动旅游地图）在独立仓库 travel-guide-site，部署于 /tg/ 前缀下。

## 结构
- index.html 单文件博客首页（hero/路线/优势/项目案例/技术栈/文章位/动态/合作/FAQ/联系）
- 视觉与产品站同一套设计语言（深navy+金）

## 部署
服务器 /var/www/blog = 本仓库 clone；cron 每 5 分钟 pull；nginx 根指向本目录。
