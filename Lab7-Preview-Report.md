# Lab7 Preview Report 
### Topics
* Source code debugger 
* System emulator (e.g., QEMU) 

### Source code debugger
* **Introduction**  
 Debugger(通常翻譯為除錯器)，顧名思義，最大的功能就是debug，用於偵測來源階段(source level)或象徵階段(symbolic level)的程式錯誤，而用以偵測來源階段錯誤的debugger稱為source code bugger。debugger能夠讓程式碼在指令組模擬器(instruction set simulator，簡稱ISS)中檢查運行狀況並且選擇性地執行，對於程式開發來說是相當有幫助的工具，然而會略微降低程式運行的速度。  
  GDB(GNU Debugger的縮寫)，是一種廣泛用於類UNIX平台上的debugger，支援C、C++、Pascal以及FORTRAN等程式語言的除錯。最初在1988年由理察·馬修·斯托曼（Richard Stallman所撰寫，最大的特色在於能夠進行遠端偵錯，但因為沒有圖形化的使用者介面，所以比較難以上手。現在已經有不少相關輔助程式出現，便利性獲得提升的同時功能也更加齊全。
* **Related parts of our lab**  
 在這個lab中，我們將要使用GDB對helloworld.c這個程式進行檢查。以前我們只能透過自己檢查每一行程式碼來找出錯誤，然而在這次的lab安裝完GDB後，debug變得比較方便而且有效率，未來在編寫較多行、複雜的程式時，除錯就不必花那麼多時間。
* **Questions about the topic or our lab**  
 目前沒有問題

### System emulator (e.g., QEMU)
* **Introduction**  
 Virtual Machine(虛擬機器)是指一種可以在電腦平台和終端用戶之間建立環境的軟體，終端用戶可以基於這個軟體所建立的環境來操作軟體。根據運用以及與非虛擬機的相關性可以分為系統虛擬機器(System emulator)和程式虛擬機器兩種，種類和應用較廣的是系統虛擬機器，例如QEMU和Windows系統常用的VMWare。  
 QEMU是一套自由軟體，由Fabrice Bellard編寫而成，最為人所熟悉的就是高速度及跨平台這兩個特性。QEMU主要有兩種運作模式，使用者模式(User mode)和系統模式(System mode)，前者可以開啟並運作在不同CPU所編譯的Linux程式，後者則能模擬整個電腦系統，甚至在僅僅一部主機上模擬許多不同的虛擬電腦。
* **Related parts of our lab**  
 在硬體尚未準備好的情況下，使用虛擬機器來進行模擬是相當常見的手法之一，而在這個lab中我們就是要利用QEMU來模擬Nitorgen6X運行程式，並利用gdbserver進行遠端控制GDB除錯。
* **Questions about the topic or our lab**  
 目前沒有問題