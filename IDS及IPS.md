引用自：[今天聽的演講"入侵偵測防禦系統"](http://kewang.pixnet.net/blog/post/3021603-今天聽的演講%22入侵偵測防禦系統%22)<br>

## 入侵偵測系統 (Intrusion Detection System, IDS)

* 透過 [sniffering](#sniffer) (tapping)，也就是以第三者的角度來擷取網路封包，然後再利用分析軟體分析這些封包是否有害，進而丟出TCP Reset的封包給攻擊者(attacker)以及受害者(victim)，告知連線中斷<br>
![IDS](http://pic.pimg.tw/kewang/normal_1172737832.png)

* Monitor => Log => Alert => 送 TCP Reset 給 attacker 和 victim => 送訊息給防火牆，要求更改 IP rules<br>

* 架構：<br>

 1. **Host Target Co-Location<br>**
  將 IDS 與欲偵測的系統放置於一起
 2. **Host Target Separation<br>**
  將 IDS 與欲偵測的系統分開放置 (使 IDS 不至於輕易暴露在駭客面前)

* 資料收集：<br>

 1. **Host-Based Monitors<br>**
  由系統內部的程序(process)、 稽核(audit)資料、 日誌檔(logs)收集偵測的數據
 2. **Network-Based Monitors<br>**
  由 TCP / IP 網路封包(packets)的傳輸模式

* 分析類型：<br>

 1. **Misuse Detection<br>**
  分析流量的運作模式(pattern)是否為惡意程式...，無法防範為未知型的流量
 2. **Anomaly Detection<br>**
  分析流量是否偏離可接受的行為框架或是有任何的反常行為，可偵測未知的流量但是易誤報

* 分析時間安排(timing)：<br>

 1. **Interval / Batch mode<br>**
  資料經過處理並整理為一個檔案後交給系統分析，用於 Host Target Separation
 2. **Real time<br>**
  支援高頻寬、高速的網路，具有即時處理事件資訊和入侵偵測的作用  

* 缺點：<br>

  1. 網路流量過大時，IDS會無法即時擷取封包，所以常常會造成誤判的情形
  2. 擋不住flash attack之類的攻擊，也就是非常快速的攻擊
  3. 只分析OSI的2至4層，所以有些像是buffer overflow或SQL slammer之類的攻擊就沒辦法阻擋

## 入侵防禦系統(Intrusion Prevention System, IPS)

* 直接將 IPS 擺在 attacker 以及 victim 的中間，不像 IDS 是用 sniffering ，IPS 用的就是屬於 in line 的方式，所有的網路封包一定要經過  IPS 才能送到目的端<br>
![IPS](http://pic.pimg.tw/kewang/1172737833.png)

* Monitor => Log => Alert => Block<br>

* 特性：<br>

  1. deep packet inspection深層檢測，也就是可以檢查OSI的2至7層
  2. inline mode，直接將IPS擺在attacker及victim的中間
  3. real-time detection即時偵測
  4. proactive prevention主動預防
  5. wire-line speed線速，幾乎沒有什麼延遲時間



### 名詞解釋：
<a name="sniffer"></a>
1. 封包擷取方法 – Sniffer

> 乙太網路中是基於廣播方式傳送資料的，也就是說，所有的實體信號都要經過我的機器，網卡可以置於一種模式叫混雜模式（promiscuous），在這種模式下工作的網卡能夠接收到一切通過它的資料，而不管實際上資料的目的位址是不是他。這實際上就是我們 Sniffer 工作的基本原理讓網卡接收一切他所能接收的資料。