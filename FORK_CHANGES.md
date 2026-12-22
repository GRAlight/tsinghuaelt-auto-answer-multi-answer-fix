# Fork Changes

本仓库 Fork 自 [wwwwwws23p/tsinghuaelt-auto-answer](https://github.com/wwwwwws23p/tsinghuaelt-auto-answer)。

基于上游版本 **v1.4.1** 进行修改，主要增加对填空题多答案分隔符的支持。

## 修改内容

- 新增对填空题多个答案的支持
  - 支持半角斜杠 `/` 分隔多个答案
  - 支持全角斜杠 `／` 分隔多个答案
  - 支持分号 `;`  `；` 分隔多个答案
  - 支持逗号`,`  `，` 分隔多个答案
- 更新 `tsinghuaelt-auto.user.js`
  - 支持解析并提交包含分隔符的多答案
- 更新 `README.md`
  - 补充填空题多答案的使用说明
  - 说明答案提取和提交行为
- 版本标识：`1.4.1-fix.1`（表示基于 1.4.1 的个人修复版，非官方迭代）

## 说明

- 本仓库为个人 Fork 修改版，不代表原作者官方版本。
- 原项目版权及许可证遵循上游仓库的 `LICENSE`。
- 如上游后续发布新版本，本 Fork 可能不会自动同步。

## 上游链接

- 原仓库：https://github.com/wwwwwws23p/tsinghuaelt-auto-answer
