# 尾牙抽獎程式

一個可以直接在瀏覽器使用的尾牙隨機抽獎網頁（靜態網站，GitHub Pages 發布）。

## 功能

- 自訂活動名稱、每輪抽獎名稱、參加名單與中獎人數，可重複多輪抽獎
- 可選擇排除先前中獎者，或允許重複中獎；排除名單可逐筆刪除或清空
- 抽獎使用瀏覽器加密亂數（crypto.getRandomValues）洗牌，並在歷史紀錄保留洗牌順序供查核
- 保留抽獎歷史，可複製或下載紀錄
- 資料保存在瀏覽器 localStorage，重新整理不會消失（名單不會上傳到任何伺服器）
- 舞台／投影模式
- 中獎拍手音效（8 秒，可開關，有試聽按鈕）

## 音效來源

拍手音效剪輯自 Sandermotions 的音樂廳觀眾拍手錄音，授權為 CC0 1.0：
https://commons.wikimedia.org/wiki/File:277021_sandermotions_applause-2.wav
