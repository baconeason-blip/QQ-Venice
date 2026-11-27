# QQ Venice

沉沒中的威尼斯 — 互動式網站。

點下方九顆按鈕，看自然與人為因素如何把這座城市壓進水裡。效果可疊加。

👉 **線上版：** https://你的帳號.github.io/qq-venice/

## 水位模型

```
相對水位 = 潮位 + 海平面上升 + 地層下陷
```

| 因素 | 類別 | 貢獻 |
|---|---|---|
| Acqua Alta 高潮位 | 自然 | 潮位 110 cm |
| Natural Subsidence 自然地層下陷 | 自然 | 下陷 3 cm |
| Pumping Out Groundwater 超抽地下水 | 人為 | 下陷 12 cm |
| Burning Fossil Fuels 燃燒化石燃料 | 人為 | 海平面 +10 cm |

後三項相加 = 25 cm，即威尼斯過去一世紀流失的高程。

潮位事件（Acqua Alta／194 cm／187 cm）取最高者，不累加 —— 同一時刻只會有一個潮位。
威尼斯歷史中心高出平均海平面約 90 cm，相對水位越過這條線，聖馬可廣場就開始積水。

## 資料來源

- Tosi, Teatini & Strozzi (2013), *Natural versus anthropogenic subsidence of Venice*, Scientific Reports 3:2710
- Lionello et al. (2021), *Venice flooding and sea level — past, present, and future*, NHESS 21:2633
- 威尼斯潮汐預報中心（Centro Previsioni e Segnalazioni Maree）／ ISPRA

三項因素的百年貢獻量為依上述文獻所做之示意拆解。量尺與動畫為教學示意，非工程計算結果。

## 技術

單一 HTML 檔，純 HTML + CSS + JavaScript，無框架、無 CDN、無外部圖檔。
場景為手刻 SVG。雙擊 `index.html` 即可離線執行。
