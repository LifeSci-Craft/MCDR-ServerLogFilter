# Changelog

本插件所有值得一提的变更都记录在此。

格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

**本文件只保留最新一个版本的条目**，更早版本的记录见
[GitHub Releases](https://github.com/LifeSci-Craft/MCDR-ServerLogFilter/releases)。

---

## [1.4.5] - 2026-12-29

### 修复

- **ReDoS 探测预算与早停修复**：修复 `SHORT_PROBE_LENGTH` 边界导致短档探测预算恒被折半的问题；探测 `n` 长度超时后立即拒绝，不再继续运行 `2n` 探测，避免病态正则在加载或重载时卡顿；多字符探测样本按实际长度归一化。
- **控制台输入不再污染规则命中统计**：来自控制台的输入（含 `!!lf test <样例>`）不再递增 `rule.count` 或记录隐去日志，避免管理员自测把长期未命中规则的 `zero_streak` 误清零。
- **关服与重载并发安全加固**：关服统计与规则交接改为持锁一次性快照读取；`_build_rules()` 改为返回不可变结果并在重载互斥锁内原子提交，避免重载失败留下半更新状态。
- 修复 `i18n.py` 缺少占位符告警日志重复输出 `key` 的笔误，以及 `benchmarks/bench_filter.py` 在新 `Info` 接口下无法运行的问题。

### 性能与优化

- **逐行日志过滤热路径提速**：预绑定匹配方法、未命中与单规则命中零列表分配、延迟检查 `is_from_console`；纯字面量子串规则（含默认规则）走 `literal in content` 快速路径并跳过 ReDoS 探测。
- 正常配置加载不再在校验 JSON 之前重复执行语言探测。
- 消除 `i18n.py` 与 `__init__.py` 的循环导入，合并重复的损坏文件隔离与翻译逻辑。

### 打包与工程

- 打包器同步剥离类属性 docstring、修复 `ZipInfo` 写入未生效的 `compresslevel=9` 并去除包内 JSON 多余空白；不再将 `CHANGELOG.md` 打入 `.mcdr`（产物由 22,782 B 缩减至 20,654 B）。
- 补全审计修复与性能路径的回归测试及变异检查覆盖；CI 为 Python 3.9 矩阵固定 `ubuntu-24.04`。

### 验证

- 测试 **423 项**全部通过（Python 3.9 / 3.13，含 35 项真实 MCDR 端到端）。
- 变异检查 **60 条全部被抓**。
- 真实 MCDR **2.15.0 / 2.15.7 / 2.16.0** 三版本矩阵通过（含 MCDR 2.15.0 × Python 3.9 最低组合）。
- 产物按 `pack.py` 重建可复现，通过 `tools/check_artifact.py` 校验。
