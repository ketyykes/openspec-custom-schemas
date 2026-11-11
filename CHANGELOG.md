# Changelog

本檔記錄每個版本的改動，格式依循 [Keep a Changelog](https://keepachangelog.com/zh-TW/1.1.0/)，
版本號依循 [Semantic Versioning](https://semver.org/lang/zh-TW/)：

- **MAJOR**：artifact 組成或依賴關係改變，既有 change 不相容（例如移除某個 artifact）
- **MINOR**：新增變體或向下相容的新功能
- **PATCH**：修正錯誤、文件調整

> 這裡的版本是整個 repo 的發布版本，和各 `schema.yaml` 內的 `version:` 欄位無關；
> 後者只在該變體的 schema 出現不相容變更時才遞增。

## [Unreleased]

## [1.0.0] - 2026-11-12

首次正式版本，收錄 8 個基於 OpenSpec `spec-driven` 的 TDD 客製 schemas。

### Added

- 8 個變體：`tdd-sequential`、`tdd-subagent`、`tdd-parallel` 與各自的 `-worktree` 版，
  以及精簡版 `tdd-sequential-lite`、`tdd-sequential-lite-worktree`（無 design / overview）
- `test-plan` artifact 作為 RED 階段承諾書；tasks 強制 `RED / GREEN / REFACTOR` 前綴
- `overview` artifact：依規模（small / medium / large）組合區塊，並有
  UI Mockups、Data Model、Data Migration、Sequence Diagram 四個條件式區塊；
  為可選 artifact，建立前會用 AskUserQuestion 詢問一次
- worktree 變體的 `environment` artifact（分支名、設定指令、驗證步驟、teardown）
- subagent / parallel 變體的 `execution-plan` artifact（派發與模型選擇紀錄）
- subagent 家族以 tasks.md 群組為審查單位：每個 group 一次合併審查
  （spec 合規 + 程式品質），finding 分 high / medium / low，修復迴圈每 group
  最多 3 輪，未解的 medium 以上記錄到 design.md 的 `## Deferred Findings`
- `src/` → `build/` 單一來源產生器 `src/build.mjs`，`--check` 可偵測
  build/ 未同步、手改、孤兒資料夾與散檔
- `.gitattributes` 強制文字檔使用 LF

### Fixed

- `node src/build.mjs --check` 不再把作業系統產生的 `.DS_Store` 視為孤兒檔

[Unreleased]: https://github.com/ketyykes/openspec-custom-schemas/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/ketyykes/openspec-custom-schemas/releases/tag/v1.0.0
