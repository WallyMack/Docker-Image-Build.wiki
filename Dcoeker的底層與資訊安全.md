* [定義](#overview)
* [SETUID 所產生的資安漏洞](#Information_security)
* [Capabilities 所產生的資安漏洞](#Capabilities_Information_security)
* [UNSHARE指令](#UNSHARE)
* [Docker的一些小眉角](#Docker)
* [虛擬化](#Virt)
* [參考來源](#Reference)
***

<h1 id="overview">Docekr定義</h1>
Docker設計出來是為了保護 **" 1 "個Process**

* 這個Process在運作時，共用Docker Host的Kernel。
* Docker是局部隔離; 雖然程式隔離，但kernel共用。
* Kernel共用，所以一旦Docker的Process被控制就產生主機 Kernel被攻陷的危機，資訊安全部分需要多著墨，也是Docker學習的重點之一。
* 雖然我們在學Docker但是最後，最後我們要Dockerless - Podman，因為過多的daemon等同資安負擔 ( 背景程式，windows 稱service；linux 稱 daemon)

完全隔離(Virtualization):

* Virtual Box
* KVM

局部隔離(Container):

* Docker

***
<h1 id="Information_security">SETUID 所產生的資安漏洞</h1>

* SETUID是賦予某支程式在執行的時候的權限是以檔案擁有者的權限執行。
* 今天setuid的執行檔，假如我有組合語言能力修改這支執行檔的machine code，就等同我有root權限。  
* 所以我們不樂見自己的Linux系統有任何的setuid程式。  
* 換言之，只要有任何一個Linux user被攻陷系統裡又有setuid的程式，造成資安漏洞。  
* 台灣常見的漏洞，都從網站應用系統進入；尤其喜歡用FRAMEWORK的只要被找到漏洞的就會被攻陷。  

<h1 id="Capabilities_Information_security">Capabilities 所產生的資安漏洞</h1>

* Linux檔案系統以外，還有一套Capabilities。
* 資安漏洞劇本; setcap Python 程式擁有設定uid的能力; 運行os.setuid(0);os.system("/bin/bash") Then, you're root now!(俗稱越獄)
* 變更根目錄路徑的應用
    * 誘捕駭客，當我們發現系統很怪時;我們可以建立一個假的根目錄，等待駭客再次進來收集他更改整個系統的檔案資訊

***
<h1 id="UNSHARE">UNSHARE指令</h1>

* namespace可以把一個程式做隔離。
* 如同一開始所提到，container技術為的是保護一個程序; 也就是把一個程序隔離出來，docker公司的container技術，其實就是用Linux的name space做出來的。
* 任何一台Linux啟動，一定會啟動一個Name space，預設為"default name space"。
* 現在外面在說不要再用ifconfig這個命令，因為這個命令只能看到default network name space裡面的網路卡資訊，來取代它的是ip這個指令。

<h1 id="Docker">Docker的一些小眉角</h1>

* Docker Guest OS 的process 1一定不能被kill。
* Docker檔案系統，直接存在主機 OS的檔案目錄，換言之，如果我們找到這個目錄，就可以直接塞東西進去到container裡面；為了避免檔案系統被竄改而使用者不知道，Docker會做Digest摘要演算，來看檔案是否被改變。所以Docker在執行時，主機的CPU要夠強。

***
<h1 id="Virt">虛擬化分三種</h1>

* **全虛擬（Full Virtualization）**

    * GuestOS所有的資源都是藉由模擬出來，這樣導致效能低落；因為都需要經過一層的轉譯;
    * 比方你的實體網卡為Intel e1000，但在全虛擬狀態下就變成REALTEK螃蟹卡。
    * Guest的全部資源完全ISOLATION
* **半虛擬（Para-Virtualization）**

    * Guest OS清楚了解，自己是在虛擬環境;(Kernel修正支援的)；
* **直接存取實體資源的技術**

    * CPU VTX-X
    * 周邊裝置 IOMMU
    * 網路 SR-IOU
* **作業系統層虛擬化 （OS-Virtualization)**

    * Docker公司的container技術

***
<h1 id="Reference">參考來源</h1>

[Virtualization related notes](https://www.peterdavehello.org/2015/03/virtualization-related-notes/?amp)

[AMD(IOMMU) / Intel (VT-d)](http://benjr.tw/3610)

[Virtualization](https://honkai.pixnet.net/blog/post/159199784)
