# Lab4 Preview Report 
### Topics
* Network file systems  

### Network file systems
* **Introduction**  
 Network file systems(網路檔案系統，通常簡稱為NFS)，是一種分散式檔案系統協定，可以透過網路，讓不同的機器、作業系統分享彼此的檔案。最初由Sun Microsystems公司開發並於1984年發布，其後仍不斷進行改良，現已改進至第四版(NFSv4.1)。  
 NFS通常用在Unix作業系統上，或是類Unix作業系統(例如我們使用的Linux)，或是其他核心支援NFS的平台。比較麻煩的一點是NFS會隨機選擇小於1024以下的埠口來使用，因此多會搭配Remote Procedure Call(遠端程序呼叫，簡稱RPC)。RPC會將伺服器端每個NFS功能所對應的port number回報給用戶端。
* **Related parts of our lab**  
 這一個lab的主題就是NFS。從一開始的NFS伺服器架設，到最後的booting，幾乎每個程序都是利用NFS。前幾次的lab中，我們都不是利用NFS進行booting，但以後的lab可能都會改用NFS，器材才不容易損壞。
* **Questions about the topic or our lab**  
 1.1最後提到用/mnt/rfs的好處，其中"we do not have to reconfigure NFS setups in /etc/exports every time we changed mount points"這裡看不太懂原因。
