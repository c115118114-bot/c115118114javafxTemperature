# 溫度換算器

輸入攝氏溫度，換算成華氏溫度並顯示體感建議的 JavaFX 小工具。

## 功能特色

* 攝氏溫度即時換算為華氏溫度。
* 依溫度區間自動顯示「冷」、「舒適」、「熱」體感建議與對應卡片配色。

## 執行畫面

![執行畫面](結果畫面.png)

![輸入畫面](執行畫面.png)

![錯誤畫面](錯誤畫面.png)

## 程式架構

| 檔案 | 說明 |
| :--- | :--- |
| `AppTemperature.java` | JavaFX 畫面設計、版面配置與按鈕事件處理。 |
| `Temperature.java` | 計算類別，負責攝氏轉華氏與判斷體感建議。 |
| `style.css` | 介面配色、漸層卡片與錯誤提示框樣式。 |
| `pom.xml` | Maven 專案與 JavaFX 套件設定。 |
| `nbactions.xml` | NetBeans 專案執行設定。 |

## 開發環境

* JDK 17 或以上
* JavaFX
* Apache NetBeans
* Maven
* CSS

## 執行方式

### 使用 NetBeans
1. 下載或 Clone 本專案。
2. 開啟 NetBeans，選擇 **File → Open Project** 開啟專案資料夾。
3. 點擊工具列的 **Run Project**（綠色播放鍵）執行程式。

### 使用指令列
```bash
mvn clean javafx:run
```

## 作者
資管一甲 黃芊諭
