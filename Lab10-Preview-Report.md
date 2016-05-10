# Lab10 Preview Report 
### Topics
* Motor controls with microcontrollers
* Compass sensors

### Motor controls with microcontrollers
* **Introduction**  
 馬達的控制隨著功能、器材等會有不同方式，其中一種是利用微控制器進行控制，例如：servo motor(伺服馬達)。使用伺服系統的馬達都可以稱為伺服馬達，通常由控制器、伺服放大器和驅動、感測裝置這三大部分構成。控制器能夠發出動作指令，是指示裝置的一種，伺服放大器則會分析指示裝置的指示訊號與回饋訊號，將兩者進行比較後傳送指令使馬達動作，被稱為控制裝置，最後驅動、感測裝置會將電力供給驅動對象使其運作並偵測其狀態。伺服馬達的最大的特色在於可以進行極為精確且快速的速度控制，同時維持高穩定性與高效率的輸出。伺服馬達上有encoder可以進行回饋控制，將控制對象的訊號返回到伺服放大器。  
 伺服馬達依旋轉範圍又可以分為Standard Servo和Continuous Servo兩種，前者的旋轉範圍有限，後者則沒有。
* **Related parts of our lab**  
 這次的lab主體幾乎都是servo的控制。在一開始我們必須先測試兩個servo是否可以正常運轉，之後再進行速度的控制(2.3、2.4)、移動特定距離(2.5)、依照特定路線行走(2.6)等等練習。除此之外也會搭配whisker、Infrared Flashlights和Ultrasound等進行各種偵測。
* **Questions about the topic or our lab**  
 目前沒有

### Compass sensors
* **Introduction**  
 Compass sensors(中文稱：電子羅盤)的原理是利用其內部的非等方性磁性阻抗(AMR：Anisotropic Magnetic Resistance的簡寫)，搭配惠斯同電橋形成AMR感測器進行磁場的量測，可以分為平面電子羅盤和三維電子羅盤兩種。平面電子羅盤在使用時必須保持羅盤的水平，否則仰角會產生多餘的誤差，三維電子羅盤則在其內部加入傾角感測器和MCU進行補正。
* **Related parts of our lab**  
 最後2.12的部分，我們會使用到HMC5883L來進行x,y,z三個維度的偵測。
* **Questions about the topic or our lab**  
 目前沒有