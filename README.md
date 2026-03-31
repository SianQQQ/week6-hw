# Week 6 Assignment: Dual-Event Interpolation Shootout + Project Proposal

## Part A：雙事件內插比較（60%）

自選兩個降雨事件，比較 Kriging vs RF 在不同降雨型態下的表現差異。

### 事件選擇

| 事件 | 日期 | 資料來源 | 降雨特性 |
|------|------|---------|---------|
| 凱米颱風 | 2024/7/25 00:50 | CoLife 歷史資料庫 | 集中型強降雨，max=99 mm/hr |
| 東北季風 | 2024/1/23 05:20 | CoLife 歷史資料庫 | 均勻型低強度，max=5 mm/hr |

### 分析內容

- **A1 Variogram**：Spherical vs Exponential 模型比較 + 跨事件 variogram 疊圖
- **A2 四種內插**：NN、IDW、Ordinary Kriging、RF（1000m 網格 × 2 事件）
- **A3 不確定性**：Sigma Map 比較 + 300 字分析
- **A4 GeoTIFF**：凱米颱風 Kriging/RF 輸出（EPSG:3826）
- **A5 Bonus**：跨事件 Variogram 參數比較表

## Part B：期末專案提案（40%）

**題目**：挖子尾紅樹林 NDRE 物候與碳匯空間特性分析

利用 Sentinel-2 多年時序影像建立 NDRE 物候模型，透過 Kriging variogram 量化潮汐梯度對植被活力的空間效應。詳見 [PartB_Proposal.md](PartB_Proposal.md)。

## 資料來源

| 資料 | 來源 | 格式 |
|------|------|------|
| 雨量觀測（凱米） | CoLife 歷史資料庫 202407 | JSON |
| 雨量觀測（東北季風） | CoLife 歷史資料庫 202401 | JSON |
| 鄉鎮界 | 國土測繪中心 TGOS | Shapefile |

## 輸出檔案

- `Week6_Shootout.ipynb` — Part A 完整分析
- `PartB_Proposal.md` — Part B 期末提案
- `vario_*.png` — Variogram 比較圖
- `*_shootout.png` — 四種方法比較圖
- `*_diff.png` — Kriging vs RF 差異圖
- `sigma_maps_both.png` — 雙事件 Sigma Map
- `*.tif` — GeoTIFF 輸出

## 環境

```bash
source gis-env/bin/activate
pip install pykrige scipy scikit-learn matplotlib rasterio rasterstats
```
