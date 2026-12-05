# 赤壁之戰 · 3D 互動歷史節目

以電視特別節目的 3D 運鏡方式與特效，重現建安十三年（208 年）冬的赤壁之戰。單一 HTML 檔案，基于 Three.js，無後端、無建置流程。

## 線上版本

GitHub Pages: `https://ethanhsu.github.io/red-cliff-war/`

## 特色

- 3D 地形：長江、江北赤壁磯、江南樊口／夏口、遠山、華容道
- 三方船艦系統：曹操連環船隊（藍）、孫權水軍（紅）、劉備盟友（綠）、黃蓋火船
- 時間軸自動播放：10 幕章節（序章→三分天下），導播運鏡隨事件切換
- 計策橫幅：連環計、詐降、借東風、火攻
- 天氣系統：東南風粒子、暴風雨、火攻天色變化
- 火攻特效：粒子火焰、火光閃爍、連環鐵索燒毀
- 箭雨、船艦移動路線、地名標記（可開關）
- 戰力面板：三方兵力隨劇情動態變化
- 自由視角：滑鼠拖曳／滾輪縮放／右鍵平移；快捷鍵：空白鍵播放暫停、F 火攻、1~9 跳章節

## 使用方式

直接開啟 `index.html` 即可（需網路連線載入 Three.js CDN），或：

```bash
python3 -m http.server 8000
# 瀏覽器開啟 http://localhost:8000
```

## 技術

- Three.js 0.160（jsDelivr CDN，ESM importmap）
- 純前端單一檔案，無 dependencies 安裝需求
- OrbitControls 自由視角

## 本機開發

```bash
git clone https://github.com/Ethanhsu/red-cliff-war.git
cd red-cliff-war
python3 -m http.server 8000
```