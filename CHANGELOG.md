# Changelog

## v1.0.0 (2026-12-05)

### Added
- 赤壁之戰 3D 互動歷史節目單一 HTML（Three.js 0.160）
- 10 幕章節時間軸自動播放 + 導播運鏡
- 三方船艦（曹操連環船、孫劉聯軍、黃蓋火船）與移動路線
- 計策橫幅：連環計、詐降、借東風、火攻
- 火攻粒子特效、東南風、暴風雨天氣系統、箭雨
- 戰力面板、地名標記、自由視角、快捷鍵（空白鍵/F/1~9）
- WebGL 初始化失敗與 CDN 逾時的使用者提示

### Fixed
- `flagTexCache` TDZ 錯誤：`init()` 移至所有 const/let 宣告完成後執行
- WebGL context lost 事件的 preventDefault 處理