# Lab5 Preview Report 
### Topics
* Accelerometers
* Web framework like ruby on rails, django, etc.

### Accelerometers
* **Introduction**  
 Accelerometer(通常稱為加速規或加速計)，透過測量自身的運動情形，便能測量出加速度或重力等數值。而加速規的製作方法並不只有一種，比較常見的原理有兩種，分別是利用piezoelectric effect(壓電效應)與電容。前者內部通常會有微小的晶體結構，加速度所造成的力會對晶體產生壓力，晶體便會產生電，再透過測量電壓分析出運動的情形，另一種則是在內部設計微小的電容，運動時由於內部結構的位置會改變，其電容大小便會產生變化，測量並分析後便能得知結構如何改變，進而得知運動情形。Accelerometer的運用非常廣，最常見的例子就是手機或平板內的感應器。
* **Related parts of our lab**  
 這次的lab我們有使用一種3 axis-accelerometer(三軸加速規，2.5、2.6使用的是FRDM-KL25Z)。2.5中我們會先將其設定好並做測試，實際使用它來收集數據並利用網頁觀察。2.7中則是使用另一種三軸加速規(MMA7660FC)，雖然同為三軸加速規，其所顯示的資料比2.5中更容易閱讀。
* **Questions about the topic or our lab**  
 2.5和2.6的差別為何？

### Web framework like ruby on rails, django, etc.
* **Introduction**  
 Web application framework(網路應用框架)，通常簡稱為Web framework，具有提供資料庫存取介面、標準樣板等等功能，有助於減輕網頁開發時，共通性活動的負荷量，因此對於動態網站、網路上的應用程式及網路服務的開發有很大的幫助。從1990年全球資訊網的興起後，動態網頁的需求更加快速地膨脹，光是PHP、ASP等以樣板(Template)為主的程式語言也已經無法滿足較複雜的網頁架構的需求，於是開發團隊引入完整的物件導向觀念和技術，Web framework就誕生了。開發者只要在這套制定好了的規範和慣例下進行開發，事情就能輕鬆許多。  
而最多人使用的就是Ruby on Rails(官方簡稱為Rails，用以凸顯其與Ruby的不同性)，主要用於開發資料庫網站應用程式，最大的特色在於不需使用大量程式碼就可以完成大部分的功能。  
django也是一種Web framework，與Ruby on Rails不同的地方在於Ruby on Rails是由Ruby的語法與架構衍伸出的產物，django則是由Python寫成(吉祥物為一隻小馬)，而且注重可插拔性與可重複利用性，然而對於初學者來說比較困難而且也比較複雜，所以使用者比Ruby on Rails少一些。但兩者最大的功用同樣都在於開發網站應用程式。
* **Related parts of our lab**  
 似乎沒有
* **Questions about the topic or our lab**  
 這個主題跟這次的lab有什麼關係？