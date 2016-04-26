# Lab8 Preview Report 
### Topics
* Linux device driver
* GPIO and I2C

### Linux device driver
* **Introduction**  
 Device driver是kernel中極為重要的部分，依資料傳輸的方法的不同，又可以大致分成三種：character device driver、block device driver和network device driver。character device driver每一次的傳送字元量都不一定相同，block device driver每一次的傳送字元量則是相同的，前兩者都是由硬體傳送資料，而network device driver的資料則是由網路運送。然而也有人簡單的依是否直接透過實體來取得資料分為physical device driver和virtual device driver兩種。
* **Related parts of our lab**  
 這次的lab我們會使用skull(Simple Character Utility for Loading Localities)這個device driver。先在Linux上進行compile與測試，之後與Nitrogen6X做連結，並再次進行測試。
* **Questions about the topic or our lab**  
 目前沒有

### GPIO and I2C
* **Introduction**  
 General Purpose Input Output(中文稱通用型輸入輸出)，簡稱GPIO，通過暫存器作用的不同，PIN腳可以有GPI(通用輸入)或GPO(通用輸出)等不同用途。若作為GPI用，會讀取暫存器來確定PIN腳電位的高低；若作為GPO用，則會寫入暫存器來控制PIN腳輸出高電位或者低電位。  
 Inter-Integrated Circuit，簡稱I2C(讀作I-squared-C)，是內部整合電路的稱呼，為一種串列通訊匯流排，在1980年代由Philips公司開發。I2C可以被應用在各種控制架構上，然而節點量與總電容的限制卻使得其不能應用到長距離裝置的通訊。依傳輸速率的不同分成不同模式：標準模式(100Kbit/sec)、低速模式(10Kbit/sec)、快速模式(400Kbit/sec)與高速模式(3.4Mbit/sec)。
* **Related parts of our lab**  
 在這個lab中，我們將使用GPIO對Nitrogen6X進行PIN腳的控制與管理(步驟1.5)，而未來我們也可能需要對其他硬體(電腦或I2C)進行連接與控制，使用的都是相似的程序。
* **Questions about the topic or our lab**  
 目前沒有