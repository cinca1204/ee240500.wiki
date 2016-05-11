# Final Project Proposal
### Title
* 攻城車

### Objective
* 利用車子抵達城(選定的地點或物體)前進行攻擊(LED閃爍且蜂鳴器會響)，過程中若遇到障礙物也會對其進行攻擊，攻擊完後繞開並繼續往城的方向前進

### List of software or hardware components
* Software  
 Propeller C  
 (OpenCV)   
* Hardware  
 Boe-Bot  
 Piezospeaker  
 LED  
 Ultrasound sensor

### Schematic or flow diagram of the system
 輸入資料鎖定目標  
 -> 往目標移動  
 -> 偵測到障礙物  
 -> 避開並進行攻擊(2~4步不斷循環)  
 -> 抵達目標  
 -> 進行攻擊  
 -> 回傳攻擊完畢

### 構想與流程
* 規劃路線，設定城的位置
* 控制車子順利行駛至城的位置並進行攻擊
* 加設靜態障礙物，增加車子避開並攻擊障礙物的功能
* (增設動態障礙物，並修改上一部份)
* (將城設定為某物體，利用OpenCV進行辨識與尋找，其餘功能不變)