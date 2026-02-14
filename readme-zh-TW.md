<img src="./icon.svg" style="width: 64px; height: auto; display: block; margin-bottom: 1rem;" alt="">

Arrow
=====

***遊戲敘事設計工具***

[下載](#下載) | [運行時](#運行時整合) | [網頁版](#網頁版) | [介紹](#介紹)

Arrow 是免費、開源的*遊戲敘事設計*、*文字冒險開發*與*非線性互動故事*創作工具。

![Arrow 概覽][arrow-screenshot]

特色：

+ 完全免費，自由使用
+ 100% 視覺化開發
+ 豐富的節點系統
+ VCS 友善的存檔系統
+ 支援多人團隊共同開發
+ 可匯出為點擊式遊玩網頁
+ 可匯出為支援多語言的 CSV 檔案
+ 支援 Unicode （含 RTL、CJK 與 CTL）
+ 敘事樹安全系統

Arrow 支援多種功能，從場景、巨集、變數到角色，也包含了如邏輯判斷、玩家互動、隨機數據產生器、以及狀態管理等各類通用節點。

> 參考[介紹](#介紹)以了解更多細節。


## 下載

已編譯的 Arrow 可執行檔可以在 [releases] 下載。

下列版本為*遠未穩定的最新版本*：

+ Linux (X11) [x86_64 (64-bit)][linux-x11-x86-64-latest]
+ Windows [64-bit][win-64-latest]

> 如果您使用其他操作系統或架構，或者希望使用主分支的最新功能，可[從 Arrow 原始碼編譯與執行][wiki-build-from-source]

## 網頁版

Arrow 也可以在瀏覽器上直接執行[網頁版][web-app]。

這個程式將提供接近於最新下載版本的功能，其中最大的差異在於 ***它將專案資料與個人化設定儲存在瀏覽器中***，並添加了匯入、匯出功能，以方便與您的裝置互動。

> **請注意！**
> 由於瀏覽器的性質，**部分功能可能受到限制或無法提供**，我們*強烈建議盡可能優先使用 Arrow 電腦版*。
> 目前已知的瀏覽器限制：
> 從使用者系統載入字體（影響 Unicode 支援）、視窗管理便利性和存檔增量匯出。

> PWA 版本需要您的瀏覽器支援 `WebGl` 與 `Canvas` ，同時可使用 `WebStorage` 和 `JavaScript` （通常每個現代瀏覽器都預設支援）。

> 其使用體驗針對中大型螢幕設計。


## 運行時整合

+ [Bow]
    > 包含完整的 Arrow 運行時，以及其他更多功能。 Bow 是我們的敘事軟體開發工具以及最小測試遊戲。

+ [官方 HTML-JS 運行時][runtime-html-js]
    > 這是匯出為可遊玩網頁時使用的運行時，已經打包入 Arrow 軟體內。


## 介紹

[儲存庫維基頁面][wiki-home]有 Arrow 的說明文檔，包含[快速上手][wiki-quick-start-guide]、深入介紹各個系統、與所有節點的說明等等。


## 授權

Copyright (c) 2021-present Mor. H. Golkar and contributors

除非特例， Arrow 與此儲存庫的檔案皆以 `MIT` 授權提供。

參閱 [license][license-file] 與 [copyright][copyright-file] 以了解更多資訊。


玩得開心



<!-- Download -->
[releases]: https://github.com/mhgolkar/Arrow/releases
[linux-x11-x86-64-latest]: https://github.com/mhgolkar/Arrow/releases/download/v3.1.0/Arrow-v3.1.0-linux-x86_64.tar.gz
[win-64-latest]: https://github.com/mhgolkar/Arrow/releases/download/v3.1.0/Arrow-v3.1.0-win.64.zip
<!-- PWA -->
[web-app]: https://mhgolkar.github.io/Arrow/
<!-- Wiki -->
[wiki-home]: https://github.com/mhgolkar/Arrow/wiki/
[wiki-build-from-source]: https://github.com/mhgolkar/Arrow/wiki/build-from-source
[wiki-quick-start-guide]: https://github.com/mhgolkar/Arrow/wiki/quick-start-guide
<!-- Relative -->
[runtime-html-js]: ./runtimes/html-js/
[license-file]: ./license
[copyright-file]: ./copyright
<!-- Resources -->
[arrow-screenshot]: https://mhgolkar.github.io/Arrow/media/overview.v3.png
<!-- External -->
[Bow]: https://github.com/mhgolkar/Bow
