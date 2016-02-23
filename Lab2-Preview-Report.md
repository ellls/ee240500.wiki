#Lab2 Preview Report
##Topics
#####1.	Booting process of an embedded system board
#####2.	OS kernel and file system
###Booting process of an embedded system board
#####Introduction
<p>boot loader（U-boot):boot loader是在操作系統的內核運行之前運行的一段程序，通過這段程序，我們可以初始化硬體設備，建立內存空間的映射圖，將軟硬體環境帶到一個合適的狀態，以便為最後調用操作系統內核準備好正確的環境。U-boot是boot loader的一種，它的工作模式有啟動下載模式和加載模式。
<p>gparted:linux下的一款分區工具，可以方便創建、刪除分區，也可以調整分區的大小，移動分區的位置。
<p>tftp:一個傳輸文件的簡單協議，基於UDP協議而實現。
######過程：
<p>1.安裝kermit
<p>2.安裝、更新板子上的U-boot
<p>3.安裝tftp伺服器，並用ramdisk啟動（注意U-boot的IP設定方法）
<p>4.將kernel和rootfs安裝到SD卡中
<p>5.登錄并設定板子的網路
#####Related parts of our lab
<P>實驗的目標是啟動帶有預置內核和根目錄系統的nitrogen6x嵌入式Linux，並介紹了兩種不同的開機過程。第一種是從主機的tftp下載kernel和ramdisk根檔案系統，然後用位於DRAM中的ramfs部分啟動kernel。第二種方法是從SD卡中下載kernel，並用SD卡中的filesystem開機。
#####Questions about the topic or our lab
<P>不同的開機方式有什麼差別呢？還有其他的開機方式嗎？

###OS kernel and file system
#####Introduction
<p> kernel:
<p>操作系統的內核，用於管理存儲器、文件、外設和系統資源等。kernel通常運行進程，並提供進程間的通信。
<P>2.Linux的檔案系統（filesystem）
<P>檔案系統是檔存放在磁片等存放裝置上的組織方法。Linux系統能支援多種目前流行的檔案系統，如EXT2、EXT3、FAT、FAT32、VFAT和ISO9660。
#####Related parts of our lab
<P>本實驗涉及使用ramdisk啟動，它是內核的基本功能之一。在實驗中會常出現創建新的檔案系統，如EXT3、FAT16等，所以檔案系統也是學習嵌入式的重要部分。
#####Questions about the topic or our lab
<P>Linux的filesyster不同的檔類型是怎樣的結構？具體差別是什麼？



