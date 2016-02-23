# Lab2 Preview Report 
### Topics
* Boot loader and U-boot

### Boot loader and U-boot
* **Introduction**  
 「Boot loader」又稱Boot Code或Boot Monitor，在Linux系統的安裝與啟動扮演著極為重要的角色。在一般平台中，當BIOS完成系統初始化後，Boot Loader便會為作業系統核心提供必要的資訊，然後啟動作業系統，然而部分嵌入式平台沒有BIOS，於是初始化的工作便會交由Boot Loader來執行。而隨著嵌入式系統應用的蓬勃發展，以往的Boot loader面臨功能不足與平台支援性等問題，U-boot因此就誕生了。  
 「U-Boot」(全稱Universal Boot Loader)，是一種遵循GPL的自由軟體，目前支援大部分的嵌入式系統平台與CPU。U-Boot最早起源於名為「8xxROM」的專案，當時僅為PowerPC系統一個功能完整的Boot Loader，而後改名為「PPCBoot」，慢慢受到許多人的喜愛。之後漸漸移植到各種平台上，而隨著支援平台越來越廣，一個新的專案被建立來整合各種平台的移植版本，並將其命名為「Das U-Boot」。由於U-Boot開發的方式非常接近Linux，所以在驅動程式、編譯形式等方面有著很高的相似度。

* **Related parts of our lab**  
 這次的lab2介紹了兩種不同的booting程序，然而兩者都需要利用U-boot，因此我認為對U-boot的結構、啟動程序等有更深的了解，會讓我能更加理解嵌入式系統的booting程序。

* **Questions about the topic or our lab**  
 步驟1.2中說Nitrogen6X中已經有U-boot了所以該步驟可以省略，那是出廠設定嗎？如果改用SabreLite這一個步驟也可以省略嗎？  
