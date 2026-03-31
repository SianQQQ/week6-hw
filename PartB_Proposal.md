# 期末專案提案：挖子尾紅樹林碳吸收能力的遙測空間評估

## 組員
- 張育憲（R14623019）— 獨立進行（Data + Spatial + AI）

## 研究問題
利用 Sentinel-2 時序影像與機器學習，建立挖子尾紅樹林 NDRE 物候模型並空間化估算全區 GPP 分布。

## 資料來源
1. **Sentinel-2 L2A 多時相影像** — Google Earth Engine — NDRE/NDVI 時間序列（10-20m, 2019-2025）
2. **MODIS GPP (MOD17A2H)** — GEE — 500m 8-day GPP 作為初步校準基準
3. **潮位觀測** — 中央氣象署淡水河口站 — 計算淹水頻率（CSV）
4. **DEM 5m** — 內政部國土測繪中心 — 微地形特徵
5. **保護區範圍** — 林務署自然保留區圖資（SHP）

## 分析方法
1. **GEE 時序提取**：S2 雲遮罩（SCL）→ 計算 NDRE → 匯出像元級時序
2. **Ordinary Kriging**：處理雲遮蔽造成的時序缺值 + 分析 NDRE 空間自相關結構（揭示潮汐梯度效應）
3. **Random Forest**：以 NDRE + DEM 高程 + 潮汐淹水頻率為特徵，估算全區 GPP 空間分布
4. **物候擬合**：提取 SOS/POS/EOS 物候參數，分析空間差異

## 內插策略
兩者並用，先後關係：
- **Kriging 先行**：補雲遮蔽缺值 + 產出 Sigma Map（量化遙測資料的不確定性）
- **RF 接續**：多因子 GPP 估算（NDRE 是主特徵，地形+淹水是輔助）
- 根據 Week 6 作業經驗，Kriging 在空間自相關強的場景（如均勻型降雨）表現穩定；RF 適合整合異質資料但無原生不確定性估計

## AI 整合計畫
全程使用 Claude Code 作為 AI Co-pilot：
- **影像品質判讀**：自動評估 S2 各景雲遮蔽狀況，決定可用/棄用
- **物候摘要生成**：時序分析完成後，自動產出年度物候報告（綠化期/峰值期/衰退期）
- **互動查詢**：Folium 地圖上點選像元 → AI 結合該點 NDRE 時序 + 環境資料生成解讀

## 預期產出
- [ ] Jupyter Notebook（完整 GEE → Kriging → RF pipeline）
- [ ] Folium 互動地圖（NDRE 時序切換 + GPP 分布 + 物候參數 + Sigma Map）
- [ ] Streamlit Dashboard（整合地圖 + AI 分析面板）
- [ ] 碳吸收空間分布評估報告

## 風險評估
**最大風險**：Sentinel-2 雲遮蔽導致可用影像不足（尤其冬季東北季風期間）。**備案**：改用季節中位數合成（median composite）或補充 Landsat 8/9。
**次要風險**：無 EC 實測 GPP 做 ground truth（儀器尚未架設），期末僅能用 MODIS GPP 做初步校準。碩論正式分析將以田野 EC 數據重新校準。

## 與碩士論文的關係
本專案為碩論 RQ3（遙測尺度擴充：NDRE → GPP 驗證）的先期建設。期末完成的 GEE pipeline、Kriging 方法、RF 模型架構將直接成為碩論 Ch4 §4.3 的分析基礎，待田野 EC 數據到手後進行正式校準。
