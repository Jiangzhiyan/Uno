# Arduino UNO 循跡小車與機械臂

這是 Arduino UNO 電子實習作品。小車沿線行駛，兩個避障感測器同時輸出低電位時會停車，校準舵機，依序完成三次抓取與放置，然後停在原地。主程式在 [src/final.cpp](src/final.cpp)，包含完整的動作順序和各次抓放的角度。

## 接線對照

| 元件 | 程式使用的 UNO 腳位 |
| --- | --- |
| 左、右循跡感測器 | A2、A3 |
| 左、右避障感測器 | A1、A0 |
| 左馬達前進、後退控制 | A5、D8 |
| 右馬達前進、後退控制 | A4、D12 |
| 底座、後臂、前臂、夾爪舵機 | D11、D5、D3、D6 |

抓取與放置的角度集中在 `src/final.cpp` 開頭的 `*Pick1` 至 `*Pick3`、`*Place1` 至 `*Place3` 常數。更換機械臂後，先確認各關節的實際行程，再執行整套動作。

## 編譯與燒錄

在裝有 PlatformIO Core 的環境中，從專案根目錄執行下列指令。也可以用 CLion 的 PlatformIO 整合開啟同一目錄。[platformio.ini](platformio.ini) 已設定 Arduino UNO、Arduino framework 與 Servo 程式庫。

```sh
pio run -e uno
```

接上開發板後，執行 `pio run -e uno -t upload` 燒錄。使用 CH340 的相容板時，先確認系統能辨識序列埠。

## 早期實驗

[Archived](Archived) 收錄 LED、馬達轉向、循跡與抓取的早期版本，可和目前的整合程式對照閱讀。
