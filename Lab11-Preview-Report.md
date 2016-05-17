# Lab11 Preview Report 
### Topics
* Short range and low power wireless protocols (e.g., zigbee)
* AT commands

### Short range and low power wireless protocols (e.g., zigbee)
* **Introduction**  
 Wireless protocol(中譯：無線通訊協定)種類繁多，較常見的包含藍芽、SMS與Zigbee等，這些例子由於能量隨距離減少的速度較快，所以傳輸範圍通常會受到限制，而且速度也比較慢，發生bit error的機會也比較高(但還是很小)。Zigbee(又稱紫蜂)的原理近似於WIFI，最多支援65536(2^16)個節點，有耗電量低、成本低、安全性高等優點，2008年1月已經釋出V1.2。與WIFI相比，傳輸速度較慢但耗電量比較低，安全性也高很多。然而WIFI的開發較容易，所以目前大部分的智慧型產品還是使用WIFI。
* **Related parts of our lab**  
 這次的lab我們會使用支援Zigbee的XBee。剛開始時先利用X-CTU做測試，然後與kernel做連接，且再次進行測試。最後進行programming，並與板子和Boe-Bot連接。
* **Questions about the topic or our lab**  
 目前沒有問題

### AT commands
* **Introduction**  
 Hayes command set(中譯：海斯指令集)起初是專門針對海斯智慧300這種數據機所開發的語言，演變至今，大部分的數據機都遵守海斯指令集。海斯指令集有許多短的字串構成，這些短的字串會再組成長的命令，用來代表撥號、掛號或改變通訊參數等動作。指令集可以被區分為四個部分：基本指令集、延伸指令集、特殊指令集和暫存器指令集，基本指令由一個大寫字母和一個數字組成，延伸指令是基本指令的變化，由基本指令前面加上一個&組成，特殊指令通常包含\或%，暫存器指令則會給予暫存器Sr(r是暫存器編號)一個值。每一行指令都以AT(attention的簡寫)為起始，所以海斯指令集又稱AT指令集，^M則是結束字元。
* **Related parts of our lab**  
 這個lab會利用海斯指令集來測試與控制Xbee，並且設定MY/DL
* **Questions about the topic or our lab**  
 目前沒有問題