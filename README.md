# 计算机科学与工程学院教师研究导航

[打开教师目录](https://yaowenhu-pm.github.io/uestc-scse-faculty-explorer/) · [查看学院官网](https://www.scse.uestc.edu.cn/js_sz.jsp?urltype=tree.TreeTempUrl&wbtreeid=1081) · [报告资料变化](https://github.com/yaowenhu-pm/uestc-scse-faculty-explorer/issues/new?template=data-correction.yml)

按研究主题查找电子科技大学计算机科学与工程学院的教师，再到学院原文核对项目和研究方向。

**覆盖 189 人。** 官网资料采于 2026-09-01，分级规则复核于 2026-09-21。复核没有重新采集官网。分级只说明公开证据的情况，不评价教师能力、教学质量或指导体验。

## 试着查一个方向

1. 搜索“数据安全”，观察人数与研究方向，再用职称或院系缩小范围。
2. 点击一张教师卡片，核对列出的项目年份、本人角色和来源。若搜不到，试着换成更短的关键词，清除筛选。
3. 回到官网读近期成果。发现资料变化，可在纠错入口附上官网链接、原文摘录、年份与要改的字段。请勿提交私人联系方式。

目录默认沿用学院顺序。按证据等级排序时，先看 S 到 E 的基础档，再看加、中、减档，同档按证据分降序。可按全部 18 档筛选。详见[分级说明](methodology.html)、[重评方案](docs/rating-v2-plan.md)和[历史界面方案](docs/implementation-plan.md)。

## 本地运行

需要 Node.js 22+：

```powershell
npm run check
npm run serve
```

打开 `http://127.0.0.1:4173`。

## 数据更新

公开数据由白名单导出器生成。先保存上次快照，核对名录增减、新增年份和缺失字段，再执行以下命令。

```powershell
npm run data
npm run validate
```

默认从现有公开教师信息和 `data/rating-evidence.json` 重算，无需完整私有数据库。通过 `FACULTY_SOURCE` 可指定规范化来源；本地复核时还可设置 `FACULTY_PACKETS`，逐字检查摘录与保存的官网快照一致。

v2 将研究荣誉、科研项目、代表成果、近年记录和证据覆盖分开评分，S/A/B 另设必要证据门槛，不设人数比例。见 [完整重评方案](./docs/rating-v2-plan.md) 和 [重评结果](./docs/rating-v2-report.md)。2026-09-21 的重评使用 2026-09-01 快照，未重新抓取官网。

欢迎通过 Issue 或 PR 补充教师官网链接、相关原文、年份和本人角色；在 `data/rating-evidence.json` 中更新相应评估后运行 `npm run check`。具体档位由资料复核确定，分数与等级由代码计算。不要仅修改导出的等级或分数。

公开导出不包含邮箱、电话、办公地点、照片、完整履历、原始 HTML、哈希、抓取日志或浏览器状态。CI 会再次扫描敏感字段。

### 新快照核查

- [版本记录](data/data-version.json)区分采集与复核。只改规则时沿用原采集日，刷新官网时先保留原始公开输入的版本。
- 建立新快照前复核[规则中的年份与日期](scripts/rating-rules.mjs)、[名录人数与声明](scripts/build-public-data.mjs)、[完整性断言](scripts/validate-public-data.mjs)、相应测试及页面说明。人数改变时先核对增减原因，保留校验。
- 对比输出差异，检查公开字段和原文依据。不要把未经脱敏的材料放进 `data/`，该目录的 JSON 会随网页发布。

## 发布

`main` 分支通过 GitHub Actions 校验并部署到 GitHub Pages。工作流只发布以下白名单内容：

- `index.html`
- `methodology.html`
- `404.html`
- `styles.css`
- `app.js`、`faculty.js`、`grade-bands.js`
- `data/*.json`
- `DATA_NOTICE.md`

GitHub Actions 不直接访问学院官网；官网刷新在本地可见浏览器环境中完成，复核后再生成公开数据。

## 许可与数据说明

原创代码采用 MIT License。学院官网数据、教师资料和证据摘录不属于 MIT 授权范围，详见 [DATA_NOTICE.md](./DATA_NOTICE.md)。
