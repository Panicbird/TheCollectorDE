# TheCollectorDE

目前版本 **0.8.1.15**，適用於 Dalamud API 15。此倉庫提供 DE 版安裝包與更新清單。原作為 Ashy 的 [The Collector](https://github.com/Ashylila/TheCollector)。

## 本版修正

補貨返回兵營時等待正確區域與 vnavmesh 就緒，尋路失敗自動重試。

## 安裝

1. 在遊戲輸入 /xlsettings，前往 Experimental → Custom Plugin Repositories。
2. 加入下方網址，勾選啟用並儲存。已加入者可直接重新開啟 /xlplugins。
3. 在「所有外掛程式」選擇「所有」，搜尋 **TheCollectorDE** 並安裝。
4. 輸入 /collector 開啟主畫面。

`	ext
https://raw.githubusercontent.com/Panicbird/TheCollectorDE/main/pluginmaster.json
`

DE 版沿用 TheCollector 內部名稱。請勿與原版或本機開發版同時啟用。切換版本前請先備份設定。

製作清單需要 Artisan，移動需要 vnavmesh，跨服返回母服需要 Lifestream。請依使用的功能啟用相關插件。

## 安裝包驗證

TheCollectorDE-0.8.1.15.zip 的 SHA-256 為 A4D695828B664A8C1CB71BCE1DA51FA2AF832DE132B81873B5A913DBECABACF4。
