# Lab3 Preview Report 
### Topics
* Cross-compiler tool chains
* CMake 

### Cross-compiler tool chains
* **Introduction**  
  隨著嵌入式系統的發展，有時會遇到不易執行編譯的情況，多數情況是由於平台的軟、硬體資源不足。如何利用有限的資源來實現設計功能，於是成為了一個重要的課題，因此我們會使用cross compiler(交叉編譯器)取代一般的編譯器。對於剛接觸嵌入式平台，無法自己進行編譯的人，則可以利用現成的tool chains，裡面已經存有前人寫好的各種原始碼，可以省去許多麻煩。基本上所有的tool chain都至少具備ld(loader)、as(assembler)、c complier、c library、debugger等開發過程中所不可或缺的工具。
* **Related parts of our lab**  
   在這次的lab3中，一個重要的學習目標便是成功安裝cross-compiler tool chain。完成個步驟後，對於各種程式的編譯就能更快速，而對象也更為廣泛。相信對於以後的lab也有很大的幫助。
* **Questions about the topic or our lab**  
    gcc和g++的差別為何？我們以前都只使用gcc為什麼還要安裝g++？

### CMake
* **Introduction**  
  CMake(全稱：cross platform make)是一種開放原始碼的跨平台自動化建構系統，其組態檔取名為CmakeLists.txt。Cmake並不直接建構出最終的軟體，而是先產生標準的建構檔，之後再依一般的建構方式使用。內建C、C++、Fortran、Java的自動相依性分析功能，其腳本語言支援SWIG、Qt、FLTK。與GNU的Autotools相比，語法、建構過程比較簡單，而且支援的平台很多。
* **Related parts of our lab**  
   CMake可以用於控制軟體編譯的程序，在這個lab中，我們即是利用它來設定自動交叉編譯。而且他的彈性很高，使用以及修改上都比較方便。
* **Questions about the topic or our lab**  
     CMake對於較複雜的腳本設計，雖然建構過程簡單，但是否有除此之外更適合的工具？