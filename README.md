# 花muse卷环游中国 · 公网版

纯静态网站，无构建步骤，可直接部署到 GitHub Pages（仓库 Settings → Pages → 选择分支根目录或 `/docs`，把本目录内容放进去即可）。所有路径均为相对路径。

## 文件

- `index.html` — 页面（今日明信片、地图路径、换乘链、相册、128 站路线），运行时读取 `data.json`
- `data.json` — 全部数据：`progress` 进度、`postcards` 已到达明信片、`routeStops` 128 个县级站点（含坐标与每段换乘链 `legs`）
- `assets/` — 明信片图片

## 每日更新步骤（自动任务执行）

1. 把当天合照图片放入 `assets/`，命名 `YYYY-MM-DD-<城市拼音>.webp`（如 `2026-12-25-kunshan.webp`）。
2. 更新 `data.json`：
   - 在 `postcards` 数组末尾追加当天明信片对象（字段与已有条目一致：`stopIndex`、`date`、`province`、`city`、`county`、`landmark`、`lat`、`lng`、`transport`、`legs`、`diary`、`fact`、`souvenir`、`festival`、`color`，以及 `image: "assets/<文件名>"`）。站点信息从 `routeStops[stopIndex]` 复制，不要改路线数据。
   - 更新 `progress.visitedStops`、`progress.visitedCounties`，把新省份加入 `progress.visitedProvinces`（如有）。
   - 更新 `updatedAt` 为当天日期，`nextHint` 为下一站悬念提示。
3. 校验：`python3 -m json.tool data.json > /dev/null` 确认 JSON 合法；确认 `image` 路径文件存在。
4. 提交并推送到 GitHub 仓库，GitHub Pages 会自动发布，公网版即完成当天更新。

## 说明

- 地图为经纬度投影自绘 SVG（无外部瓦片依赖，中国大陆可直接打开），标记按 `routeStops` 真实坐标绘制；已走实线、未来虚线、当前位置大标记。
- 路线共 128 站，覆盖全部 34 个省级地区，站点粒度到县/县级市/自治县/市辖区。
