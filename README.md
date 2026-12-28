# 小花卷环游世界 · 公网版

纯静态网站，无构建步骤，部署在 GitHub Pages（仓库 `duxuanuxDesign/huamusejuan-china-trip`，`main` 分支根目录）。公网地址：https://duxuanuxdesign.github.io/huamusejuan-china-trip/ 。所有路径均为相对路径。

环球路线共 365 站，覆盖六大洲、152 个国家和地区，一天一站走满一整年，每站一个世界著名城市与标志性建筑，从上海出发、最终回到上海。之前的中国篇 5 站（上海东方明珠、苏州周庄、苏州拙政园、无锡鼋头渚、南京中山陵）保留为纪念。

## 文件

- `index.html` — 页面（最近明信片、环球进度、世界路线图、换乘链、环球相册、中国篇纪念、365 站环球路线、嘉宾报名按钮与 Tally 弹窗），运行时读取 `data.json`
- `data.json` — 全部数据：`title`/`subtitle`、`progress` 环球进度（`worldVisited`/`worldStops`、已点亮大洲与国家、中国篇站数）、`nextHint`、`festivalToday`、`postcards` 已到达明信片、`routeStops` 全部站点（中国篇 5 站 + 环球 365 站，含 `chapter`/`chapterIndex`/`continent`/`country`/`city`/`area`、坐标与每段换乘链 `legs`）。明信片图片以压缩后的 data URI 内嵌在 `image` 字段（推送只能传文本）。新合照为竖版 3:4 海报风格（上约 62% 照片、下约 38% 近黑信息区），页面按 3:4 完整展示、不裁切。

## 每日更新步骤（自动任务执行）

1. 调用空间 `hua-musejuan-huan-you-zhong-guo` 的 `getState` 动作拿到最新全部数据，按现有 `data.json` 字段结构重写（`title` 为「小花卷环游世界」），不要编造站点。
2. 每张明信片的 `image` 写成压缩后的 data URI（最长边 1000px、WebP 质量约 78）；历史明信片已有 data URI 的保留复用，不要丢失（中国篇 5 张永久保留）。
3. 校验：`python3 -m json.tool data.json > /dev/null` 确认 JSON 合法；明信片数与环球进度一致。
4. 用 `/opt/hatch/bin/github push-files` 只推送 `data.json`（owner=`duxuanuxDesign`，repo=`huamusejuan-china-trip`，branch=`main`），把新 commit SHA 追加记录到部署目录同级的 `china-trip-deploy.muse-github-snapshot-sync.json`，等约一分钟后打开公网地址验证。

## 说明

- 地图为经纬度投影自绘 SVG 世界路线图（无外部瓦片依赖，中国大陆可直接打开），标记按 `routeStops` 真实坐标绘制；已走实线、未来虚线、当前位置大标记，跨日期变更线的路段自动断开。
- 嘉宾报名：页面顶部「🐾 我要一起旅行」按钮打开 Tally 表单 https://tally.so/r/2jr78M 弹窗，访客上传宠物/形象照片与邮箱，次日入镜并接收每日合影邮件。
