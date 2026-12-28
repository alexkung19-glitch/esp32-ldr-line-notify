# ESP32 光敏電阻與 LINE 通知


## ⬇️ 展示與索引

- **本 repo**：https://github.com/alexkung19-glitch/esp32-ldr-line-notify
- **總覽與完整學習路徑**：https://github.com/alexkung19-glitch/esp8266-iot-coursework
- 本 repo 無 Release、未啟用 GitHub Pages；以下方 sketch 索引表為展示入口。

## 驗證狀態（誠實標示）

| 項目 | 狀態 | 說明 |
|---|---|---|
| 課程 sketch | ⚠️ 課程作品、未重測 | 2024 年課程作業整理版，未逐支實機重新編譯/燒錄驗證 |
| 帳密去敏 | ✅ 已檢查 | Wi-Fi 密碼、LINE token、Apps Script ID 已改佔位符，掃描未發現真實憑證 |
| LINE Notify 功能 | ❌ 服務已終止 | LINE Notify 已於 2025-03-31 終止，相關 sketch 現在無法照原方式運作 |
| 啟動檢查更新 | — 不適用 | 純 Arduino sketch，無可執行程式可檢查 GitHub Release |

大學時期（2024 年）ESP8266 / ESP32 IoT 課程作業的一部分，依主題自總覽 repo 拆分整理。ESP32 版本的 LDR 光敏電阻系列：從 Serial/網頁讀值、遮擋偵測、NTP 時段判斷使用狀態，到 LINE 通知與 Sheets 上傳嘗試。

> 所有 Wi-Fi 帳密、LINE Notify token、Google Apps Script ID 都已移除並改為佔位符，使用前請換成自己的設定，**不要把真實密碼或 token commit 進版控**。
> 總覽與完整學習路徑見 [esp8266-iot-coursework](https://github.com/alexkung19-glitch/esp8266-iot-coursework)。

## 包含的 sketch

| 作業 | 功能 | 主要函式庫 | 備註 |
|---|---|---|---|
| [WiFildrPin](sketches/WiFildrPin/WiFildrPin.ino) | LDR 光敏電阻讀值（Serial） | WiFi（核心） | ldrPin=32 |
| [8266WiFildrPin](sketches/8266WiFildrPin/8266WiFildrPin.ino) | LDR 光敏讀值網頁顯示 | WiFi（核心） | 檔名含 8266，但用 WiFi.h 且 ldrPin=32，歸 ESP32 |
| [32sWiFildrPin](sketches/32sWiFildrPin/32sWiFildrPin.ino) | LDR 遮擋偵測 + LINE 通知 | TridentTD_LineNotify | ldrPin=32 |
| [32sWiFildrPinB](sketches/32sWiFildrPinB/32sWiFildrPinB.ino) | LDR + NTP 時段判斷使用狀態 + LINE 通知 | TridentTD_LineNotify、NTPClient | ldrPin=32 |
| [32sWiFildrPinC](sketches/32sWiFildrPinC/32sWiFildrPinC.ino) | LDR 光敏 + LED 控制（無網路） | —（Arduino.h） | ldrPin=32、ledPin=2 |
| [32sWiFildrPin_Sheet](sketches/32sWiFildrPin_Sheet/32sWiFildrPin_Sheet.ino) | LDR + Sheets 上傳（未完成） | TridentTD_LineNotify | loop 為空、ON_Board_LED/client 未定義，屬未完成草稿 |
| [32sWifiLINE](sketches/32sWifiLINE/32sWifiLINE.ino) | LINE Notify 通知測試 | TridentTD_LineNotify |  |

## 使用方式

1. 安裝 Arduino IDE，並在「開發板管理員」安裝 ESP32 開發板套件，選擇對應開發板（例如 ESP32 Dev Module）。
2. 依索引表安裝需要的函式庫（第三方函式庫未隨附，請從 Arduino 函式庫管理員或官方 GitHub 取得）。
3. 打開 sketch，把佔位符換成自己的設定：
   - `YOUR_WIFI_SSID` / `YOUR_WIFI_PASSWORD`：Wi-Fi 名稱與密碼
   - `YOUR_LINE_NOTIFY_TOKEN`：LINE Notify token（見下方終止服務提醒）
   - `YOUR_GOOGLE_APPS_SCRIPT_ID`：Google Apps Script 部署 ID（Sheets 上傳用）
4. 依各 sketch 註解與索引備註接線（腳位以程式碼常數為準），上傳後開 Serial Monitor（多數為 115200）看 IP 與讀值。

## 安全與服務提醒

- 不要把真實 Wi-Fi 密碼、token、Apps Script ID 寫死後公開上傳；本 repo 已全數改為佔位符。
- **LINE Notify 已於 2025-03-31 終止服務**：含 LINE Notify 的作業目前無法直接運作，需改用其他通知方式（例如 LINE Messaging API、Telegram Bot、Discord Webhook 等）並改寫通知段落。

## 相關 repo

- 總覽：[esp8266-iot-coursework](https://github.com/alexkung19-glitch/esp8266-iot-coursework)（全部 20 支作業索引與學習路徑）
