# CHANGELOG

> 项目：ClassFlow v1.1 增量优化（课堂数据仓 + 公平考核增强）
> 格式：按版本倒序记录。每条含「改动文件 / 改动原因 / 验证命令 / 结果」。

---

## [1.1.0] - 2026-12-21

### 新增（feat）

- **feat(classflow): 增加名单导入健壮性校验（A1 / FR-02）**
  - 改动文件：`05-实施成果/src/core/roster-validator.js`
  - 改动原因：修复 P1——重复学号、非法学号、专业缺失可进入后续流程，污染统计。
  - 验证命令：`node 05-实施成果/scripts/test-runner.js`（TC-02 / TC-03 / TC-04）
  - 结果：重复学号输出行号提示；非法学号（非 8–12 位）定位到行；专业缺失填「未填写」并标注；500 行解析 ≤ 1 秒；全部 PASS。

- **feat(classflow): 实现可复现随机点名（FR-09 / 方向 2）**
  - 改动文件：`05-实施成果/src/core/random-roll.js`、`05-实施成果/src/core/sha256-browser.js`
  - 改动原因：修复 P5——点名结果不可复现、学生质疑无证据。
  - 验证命令：`node 05-实施成果/scripts/test-runner.js`（TC-12 / TC-13）
  - 结果：同种子同快照结果一致；快照变更后摘要不同；全部 PASS。

- **feat(classflow): 实现防重复作答与透明评分（FR-10 / FR-11）**
  - 改动文件：`05-实施成果/src/core/answer-guard.js`、`05-实施成果/src/core/stats.js`、`05-实施成果/docs/rules.md`
  - 改动原因：修复 P5——重复作答、代答、评分口径不可查。
  - 验证命令：`node 05-实施成果/scripts/test-runner.js`（TC-07 / TC-13）
  - 结果：30 份答卷唯一计数；重复提交被拦截；正确率 / 难度 / 选项分布 / 规则版本可导出。

- **feat(classflow): 建立过程化课堂数据入仓（FR-05 / FR-06 / FR-12 / 方向 1）**
  - 改动文件：`05-实施成果/src/core/session-schema.js`、`05-实施成果/src/core/repo-writer.js`、`05-实施成果/scripts/archive.js`
  - 改动原因：修复 P2——考勤仅存 localStorage，换设备即丢失，无法审计。
  - 验证命令：`node 05-实施成果/scripts/archive.js --class MOCK-2026-001 --date 2026-12-15`
  - 结果：生成 `data/sessions/MOCK-2026-001/2026-12-15.json` 与 CSV，返回 40 位 commitSha；冲突时生成副本，不覆盖主文件。

- **feat(classflow): 教师身份改进（A3 / FR-08）**
  - 改动文件：`05-实施成果/src/core/auth.js`
  - 改动原因：修复 P4——前端明文口令 `isad-teacher-2026` 可被查看源码获取。
  - 验证命令：`node 05-实施成果/scripts/test-runner.js`（TC-11 关键词扫描）
  - 结果：源码与脚本中明文口令 / PAT 关键词命中数 = 0；采用 salted SHA-256 + 一次性课堂码 + nonce。

- **feat(classflow): 浏览器挂接层与演示页**
  - 改动文件：`05-实施成果/src/browser/classflow-enhance.js`、`05-实施成果/src/demo/index.html`
  - 改动原因：提供可现场演示、可复核的运行入口，且不覆盖 v1.0 原函数。
  - 验证命令：浏览器打开演示页，逐项点击五个功能卡片。
  - 结果：五项能力均可见运行输出；环境自检显示 9/9 依赖加载、白名单通过、数据边界为 mock。

- **test(classflow): 自动化测试脚本（加分项）**
  - 改动文件：`05-实施成果/scripts/test-runner.js`
  - 改动原因：提供可重复运行的验证证据。
  - 验证命令：`node 05-实施成果/scripts/test-runner.js`
  - 结果：TC-01～TC-16 共 16 条用例，覆盖正常 / 边界 / 异常 / 安全 / 兼容五类。

### 变更（change）

- **change(docs): 合并考勤与审计模块的实现文件**
  - 改动文件：`05-实施成果/src/core/session-schema.js`、`05-实施成果/src/core/repo-writer.js`
  - 改动原因：D2 追踪矩阵原计划拆为 `src/attendance/event.js` 与 `src/admin/audit-log.js`；考试时窗内为控制复杂度合并实现。
  - 验证命令：`node 05-实施成果/scripts/test-runner.js`（TC-06 / TC-09）
  - 结果：数据与接口契约不变，TC-06 / TC-09 通过；差异已在 `05-实施成果/README.md` §6 登记。

- **change(demo): 演示页重构为「教师端后台 / 学生端 / v1.1 增量核验」三视图（2026-12-25）**
  - 改动文件：`05-实施成果/src/demo/index.html`；同步 `06-测试报告.md` §3.4、`07-部署交付.md` §1.5 / §5
  - 改动原因：参考真实课堂功能口径，将原「五项 v1.1 技术核验卡片」演示页完善为三视图——教师端后台（全班名单与考勤、发起课堂互动、课末 mock 归档）、学生端（全过程行为管理与统计、每次课起始分、行为加减分、本地保存与导出），原五项技术核验卡片完整保留于「v1.1 增量核验」页。
  - 验证命令：`node --check`（内联脚本）+ `node 05-实施成果/scripts/test-runner.js` + Chrome 无头浏览器三视图真实点击
  - 结果：16/16 PASS；三视图交互 0 运行时错误；全部虚构数据、mock 模式，未触达生产仓库。

### 安全与边界

- 所有归档默认为 mock 模式，课堂号白名单校验，禁止 `main` / `master` 分支；考试期间未对线上云端或生产仓库执行写入 / 删除。
- 所有名单、学号、课堂号均为虚构；未向公共 AI 服务输入真实数据。

---

## [1.0.0] - 2026-12-11

- 基线：以教师发放的 ClassFlow v1.0 模糊原型为起点，完成阶段一至三（`01-规划与可行性.md`、`02-需求分析.md`、`03-总体设计.md`）。
