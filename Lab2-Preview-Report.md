#Lab2 Preview Report
##Topics
#####1.	Booting process of an embedded system board
#####2.	OS kernel and file system
###Booting process of an embedded system board
#####Introduction
<p> 1) 初始化 RAM
 <p>因為 Linux 內核一般都會在 RAM 中運行，所以在調用 Linux 內核之前 Bootloader 必須設置和初始化 RAM，為調用 Linux內核做好準備。
 <P>2) 初始化串口埠
 <P>Linux 在啟動過程中可以將資訊通過串口輸出，這樣便可清楚的瞭解 Linux 的啟動過程。雖然它並不是 Bootloader 必須要完成的工作，但是通過串口輸出資訊是調試 Bootloader 和Linux 內核的強有力的工具，所以一般的 Bootloader 都會在執行過程中初始化一個串口作為調試埠。
 <P>3) 檢測處理器類型
<P> Bootloader在調用 Linux內核前必須檢測系統的處理器類型，並將其保存到某個常量中提供給 Linux 內核。Linux 內核在啟動過程中會根據該處理器類型調用相應的初始化程式。
 <P>4) 設置 Linux啟動參數
<P> Bootloader在執行過程中必須設置和初始化 Linux 的內核啟動參數。
 <P>5) 調用 Linux內核映射
<P>Bootloader 完成的最後一項工作便是調用 Linux內核。如果 Linux 內核存放在 Flash 中，並且可直接在上面運行，那麼可直接跳轉到內核中去執行。但由於在 Flash 中執行代碼會有種種限制，而且速度也遠不及 RAM 快，所以一般的嵌入式系統都是將 Linux內核拷貝到 RAM 中，然後跳轉到 RAM 中去執行.

#####Related parts of our lab
<P>實驗的目標是啟動帶有預置內核和根目錄系統的nitrogen6x嵌入式Linux，並介紹了兩種不同的開機過程。第一種是從主機的tftp下載內核和ramdisk根檔案系統，然後用位於DRAM中的ramfs部分啟動內核。第二種方法是從SD卡中檢索內核，並用其中的檔系統開機。
#####Questions about the topic or our lab
<P>不同的開機方式有什麼差別呢？還有其他的開機方式嗎？

###OS kernel and file system
#####Introduction
<P>Linux檔案系統
<P>檔案系統是檔存放在磁片等存放裝置上的組織方法。Linux系統能支援多種目前流行的檔案系統，如EXT2、EXT3、FAT、FAT32、VFAT和ISO9660。
#####Related parts of our lab
<P>本實驗涉及使用ramdisk啟動，它是內核的基本功能之一。在實驗中會常出現創建新的檔案系統，如EXT3、FAT16等，所以檔案系統也是學習嵌入式的重要部分。
#####Questions about the topic or our lab
<P>Linux的filesyster不同的檔類型是怎樣的結構？具體差別是什麼？



