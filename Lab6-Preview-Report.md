# Lab6 Preview Report 
### Topics
* Root file system build tools (do not limited to Linux or Yocto)  

### Root file system build tools (do not limited to Linux or Yocto)
* **Introduction**  
 對於嵌入式系統來說，相當重要的一個部分就是root file system的建立，因為root file system儲存了系統開始運作時所需的資料和檔案。而建立root file system的工具並不只有一種，例如Bitbake、Portage等，根據使用平台或專案，甚至開發者的偏好而有不同的選擇。  
 Bitbake的功能類似於make，使用Python語言，是專門針對於嵌入式Linux平台的cross compiler環境所設計出的一種軟體組建自動化工具程式。雖然源自於Portage，但是兩者是完全獨立的軟體工具，現在由Yocto Project與OpenEmbedded負責進行維護與管理。考慮到使用Python可能會產生的維護問題，Bitbake已經內建4000多種開發時較常使用的函式與套件，對於初學者來說比較簡單。  
 Portage則是Gentoo Linux所使用的軟體套件管理系統，同樣由Python寫成，主要包含ebuild系統與emerge這兩個部分。ebuild系統由一組bash腳本程式構成，其功能為構建與安裝軟體。ebuild也是一種軟體組建自動化工具程式，可以算的上是Bitbake的前身。emerge則為ebuild提供各種介面，便於管理。Portage最大的特色在於其極高的自由度，使用者幾乎可以完全依自己的喜好和需求來調整編譯器和目標程式選項。
* **Related parts of our lab**  
 這次的lab我們便是要利用Bitbake來build system，並利用它來檢查dependency tree。熟悉後會搭配SSH進行packages的新增，並在最後為Yocto建立一個custom layer
* **Questions about the topic or our lab**  
 我們之前利用NFS build的system和這次的有什麼不同？