# RK3576：有線 IPTV 專用 Buildroot 設定

目標板為 **Firefly ROC-RK3576-PC**，設備樹為 `rk3576-firefly-roc-rk3576-pc-ir.dts`。以 SDK 的 Buildroot `d81ba3d7a9`、Rockchip Linux 6.1.84 `278b36ad8fe2` 驗證 Kconfig。以下說明包括試機設定，以及如何封裝為整張 SD 卡的 raw `.img`。

| 檔案 | 用途 |
|---|---|
| `rk3576_iptv_defconfig` | Buildroot 最小播放基準，適合後續修改 |
| `rk3576_iptv_kernel.fragment` | 合併到 SDK 的 arm64 `rockchip_linux_defconfig` |
| `buildroot.resolved.config`、`kernel.resolved.config` | SDK 解析相依性後的完整設定 |
| `sd-image-buildroot.config` | 這張 SD 映像實際使用的 Buildroot 設定（SDK 交叉工具鏈） |
| `validate-configs.sh` | 在 SDK 外另外產生兩份設定並檢查關鍵選項，不使用現有的編譯輸出目錄寫入 |
| `build-with-sdk-toolchain.sh` | 可選，用現有 SDK 的 GCC 12.3 和 Linux 6.1 sysroot 編譯相同的根檔案系統套件 |
| `make-sd-image.sh`、`iptv-play`、`S99iptv` | 製作 Firefly 整卡映像及開機播放的試機腳本 |
| `verify-iptv-userspace.sh` | 在 SDK 主機以 QEMU user-mode 檢查目標端播放插件與 RGA 連結，不需要板子 |

## 取捨

- **根檔案系統**：BusyBox、devtmpfs、有線 `eth0` DHCP、ALSA、GStreamer 和 Rockchip MPP/RGA；不帶桌面、Xorg、Wayland、PulseAudio、瀏覽器、攝影機服務，也不帶 SSH daemon。初次驗證走本機／串口 console。保留 `gst-inspect-1.0`、`modetest`、`aplay` 供硬體檢查；量產版可再移除診斷工具。
- **套件安裝**：這是 Buildroot，不是 Ubuntu，沒有 APT。要加程式，修改 Buildroot 選項後重編或自行交叉編譯。若另做 Ubuntu minimal rootfs，即使沒有桌面也可以用 APT。
- **解碼與顯示**：RTP/UDP → MPEG-TS → H.264/HEVC 硬解 → DRM/KMS/HDMI；AAC 和 MP2/MP3 由 FAAD／mpg123 軟解。SDK 已有 `mppvideodec`，且 SDK 的 `kmssink` 包含 NV15（GStreamer 名稱 `NV12_10LE40`）支援補丁；是否能直接顯示，仍取決於該板的 DRM plane 和實際格式協商。若不行，先用 RGA 轉 NV12，避免 CPU 轉 4K 幀。
- **為什麼不是原樣搬 mpv**：這份 SDK 的套件是 mpv 0.35.1 和 FFmpeg 4.4.4，不能單靠 Kconfig 得到 Ubuntu 上驗證過的 `--hwdec=rkmpp` + `scale_rkrga` 組合。若成品必須沿用 mpv 和既有遙控 IPC／OSD，應另外整合並驗證 ffmpeg-rockchip、mpv 和 GBM/EGL，再以另一份設定加入 Mali 驅動。整卡試機映像用 GStreamer 自播，不包含完整換台介面、OSD 或遙控關機。
- **核心**：保留 eMMC/SD、串口、GMAC/PHY、IPv4 multicast、DRM/VOP2、HDMI/HDMI PHY、MPP 解碼、RGA、DMA-BUF/CMA、HDMI ALSA、PWM 紅外輸入。移除 Wi-Fi、藍牙、NPU、攝影機主鏈、HDMI 輸入、硬編碼和此路徑不需要的 Mali/Panfrost。先不縮 CMA，也不改時鐘、電源、儲存和啟動分區。

## 設備樹與編譯

在 SDK 活動核心樹和已查過的 SDK 備份裡沒有找到指定的 Firefly `.dts`。工作區現有同名 `.dtb` 的 model 是 `Firefly ROC-RK3576-PC Linux HDMI`，已用它核對 GMAC、HDMI、eMMC 和 `rockchip,remotectl-pwm-v4`；SDK 下也有該 IR 和 GMAC 的 compatible 驅動。這不等於原版 Firefly DTS 已完成移植，亦不證明該 DTB 與新核心的全部 binding 相容。

SDK 目前的 `output/.config` 指向 `rk3576-evb1-v10-ipc-4x-linux`，**不能拿它來打包 Firefly 映像**。正式合包前應把 Firefly 原始 DTS 及其 `.dtsi` 引用放到與其匹配的核心樹，確認驅動與板級節點，再選 `RK_KERNEL_DTS_NAME="rk3576-firefly-roc-rk3576-pc-ir"`。不要沿用 EVB1 的 U-Boot／分區配置到 Firefly；沿用經確認的 Firefly 啟動鏈。第一輪建議用 SD 或可還原的啟動方式，不先覆蓋 eMMC。

在 SDK 主機上，將這三份輸入檔放同一目錄後執行（用新輸出目錄）：

```sh
SDK="$HOME/rel_rk3576/RK3576_LINUX"
OUT="$HOME/rk3576-iptv-out"
bash ./validate-configs.sh "$SDK" "$OUT"
make -C "$SDK/buildroot" O="$OUT/buildroot"
```

核心完整編譯請使用乾淨的核心副本及獨立的 `O=`：把 `kernel.resolved.config` 複製為該輸出目錄的 `.config`，用 AArch64 SDK 交叉工具鏈執行 `olddefconfig`、`Image`、`dtbs`、`modules`。若有用到模組，將同一次核心編譯的模組裝進 rootfs，再由已確認的 Firefly 打包流程合包。現有 SDK 的 `build.sh` 會使用其目前的 IPC 板設定，不要直接拿來生成 Firefly 映像。

## 整卡試機映像

現成檔案：`firefly-rk3576-iptv-sd.img`（501 MiB）。預設 `Firefly IPTV (SD)` 使用 Firefly 原版 6.1.84；U-Boot 選單另有 `Firefly IPTV (experimental trimmed kernel)`，供測試精簡核心。

SHA-256：`a3b20f0ce2218880d546855e489ef91ec5332e33864a75047788b72e5f53965b`

上面這個 `.img` 是原始試機版，不含後續的 UDP 接收緩衝修正。目錄中的 `iptv-play` 已預設向 GStreamer 請求 4 MiB，並在需要時提高 `net.core.rmem_max`；下次封包會帶入。已確認開機到 SD 上的 Buildroot 後，也可以把新版腳本安裝到 `/usr/bin/iptv-play`（權限 `0755`），不用重刷卡。

新版映像（v4，內容相當於 v12 更新包：遙控換台、螢幕數字、音量鍵和音量記憶、電源鍵關機、綠畫面修正、隱藏文字主控台游標，刷完不用再裝更新包）：

- SD 卡用：`firefly-rk3576-iptv-sd-v4.img`，SHA-256 `f5511d69173de0f9b2c89c793bba6f8abcceda2088075db2462dfacc70c264a8`。
- eMMC 用：`emmc/firefly-rk3576-iptv-emmc-v4.img`，SHA-256 `ea953655ece3207a3f8768c962abd632efd0a377772340cc06d25b2381d75f58`。

兩個映像的分區、啟動載入器、核心和根檔案系統內容都相同。這塊板的 U-Boot 先在 SD 卡、再在 eMMC 的第 3 分區找 `extlinux.conf`，所以同一種映像放在兩處走的是同一條開機路徑（SD 卡這條已在實機驗證）。不同的只有兩點：分區 ID 各自獨立（核心用 `root=PARTUUID=` 找根分區，兩者同時在板上也不會認錯），以及開機選單名稱（SD／eMMC）。舊的 `firefly-rk3576-iptv-sd-v3.img` 相當於 v7，沒有音量鍵。

### 寫入 eMMC

**這會清掉 eMMC 上的全部內容，包括 Firefly 的 Ubuntu 和裡面的資料，無法復原**（要回到 Ubuntu 得用 Firefly 官方固件重刷）。SD 卡不受影響；寫完之後只要插著 IPTV 的 SD 卡，板子仍然從卡開機，所以 SD 卡可以留作救援。

把 `emmc/` 裡的 `firefly-rk3576-iptv-emmc-v4.img`、`firefly-rk3576-iptv-emmc-v4.img.sha256` 和 `flash-emmc.sh` 三個檔案複製到 FAT32 USB 隨身碟的根目錄。板子從 IPTV 的 SD 卡開機，在串口執行：

```sh
mkdir -p /mnt/iptv-usb
mount -t vfat -o ro /dev/sda1 /mnt/iptv-usb
sh /mnt/iptv-usb/flash-emmc.sh
umount /mnt/iptv-usb
```

`flash-emmc.sh` 只在從 SD 卡開機的 IPTV 系統上執行；它用 sysfs 找出類型是 MMC 的那顆磁碟（不依賴 `mmcblk` 編號），先核對映像的 SHA-256，列出 eMMC 現有分區，要你輸入 `ERASE` 才動手。eMMC 上的啟動載入器若和映像裡的相同（映像裡的就是從這塊板的 eMMC 讀出來的），就不重寫那一段，只寫分區和分區表；寫完會讀回比對。看到 `Done: the eMMC holds the IPTV firmware and reads back correctly.` 之後執行 `poweroff`，拔掉 SD 卡，斷電再上電。串口應出現 `Scanning mmc 0:3...` 和 `Firefly IPTV (eMMC)`。

`emmc/test.sh` 是這支腳本的離線測試（在 Linux 上以檔案代替 eMMC）。尚未在實機寫入 eMMC，也尚未從 eMMC 開機。

`make-sd-image.sh rootfs.ext4 FIREFLY_ARTIFACTS output.img channels.m3u [SD|eMMC]` 產生 raw GPT 整卡映像（最後一個參數只決定開機選單名稱，預設 SD），並把 `playlist-update/` 的 `iptv-play`、`iptv-remote`、`iptv-osd`、`iptv-volume`、`S99iptv`、`iptv-alsa.conf`（裝成 `/etc/alsa/conf.d/iptv.conf`）、預設音量 `/etc/iptv/volume` 和頻道表放進根檔案系統。它只對檔案操作，不需要 root，也不會使用實體磁碟。`FIREFLY_ARTIFACTS` 應包含 Firefly 的 `firefly-idb-region.bin`（LBA 64 至 16383）、`firefly-uboot.itb`（8 MiB 的 U-Boot 分區）、`Image-6.1.84` 和 `rk3576-firefly-roc-rk3576-pc-ir.dtb`。只有這些啟動元件來自 Firefly，Ubuntu rootfs、userdata、救援和 eMMC 使用者資料都不複製。若同目錄有 `Image-6.1.84-iptv` 則另外加入精簡核心的試驗性選項，不改預設的 Firefly 核心。

用 Rufus 選 USB 讀卡器裡的 SD 卡，選整卡 `.img` 寫入（若提示寫入模式，選 DD）。本板的 eMMC 是板載的，不需拆除。關機插卡後正常上電；若仍進 eMMC 的 Ubuntu，可在 1500000 baud 的除錯串口中斷 U-Boot 自動開機，先用 `mmc list`、`mmc dev 1` 和 `ls mmc 1:3 /extlinux/` 確認 `mmc 1` 是 SD 且看得到 `extlinux.conf`，再執行 `run bootcmd_mmc1` 單次從 SD 開機。已從本板 U-Boot 映像確認這個命令的定義，但尚未在實機執行。不要執行 `saveenv`，也不要進入 MaskROM、Recovery 或製作「固件升級卡」。`update.img` 和 `rootfs.ext4` 都不是此整卡映像。

有線網路可接收 IPTV 時，開機會嘗試直接播第 1 台。用序列主控台執行 `/etc/init.d/S99iptv stop` 可停止自播，再用 `iptv-play 122` 或 `iptv-play 123` 試 4K，按 Ctrl-C 停播。若 122 台原生 10-bit 輸出失敗，可另試 `IPTV_RGA_1080=1 iptv-play 122`。這是三台試播版本，未加入完整頻道表、遙控換台和 OSD。

### 頻道表和遙控器更新（不用重刷）

把 `iptv-playlist-remote-update-v12.tar` 複製到 FAT32 USB 隨身碟。從 IPTV 系統開機（SD 卡或 eMMC 皆可），在串口用 `cat /proc/partitions` 確認 USB 分區（以下只在確認是 `/dev/sda1` 時照抄）：

```sh
mkdir -p /mnt/iptv-usb /tmp/iptv-update
mount -t vfat -o ro /dev/sda1 /mnt/iptv-usb
tar -xf /mnt/iptv-usb/iptv-playlist-remote-update-v12.tar -C /tmp/iptv-update
sh /tmp/iptv-update/install.sh
umount /mnt/iptv-usb
```

更新只安裝到 IPTV 映像的 Buildroot（v12 起也接受寫到 eMMC 的映像），沿用 GStreamer、MPP、HDMI 和 4 MiB UDP 緩衝。`iptv-play --list` 顯示 `/etc/iptv/channels.m3u` 的頻道；頻道號按清單順序（不是 `tvg-id`）。目前清單有 126 個 RTP 源，遙控器支援 CH+/CH-、數字加 OK、VOL+/VOL-、電源鍵關機（之後要斷電再上電才會開機）。鍵碼取自 `rk3576-firefly-roc-rk3576-pc-ir.dtb` 的 `rockchip,key_table`：數字 2 至 11、OK 352、CH+ 163、CH- 165、VOL+ 115、VOL- 114、電源 116。輸入的數字和換台後的台號顯示在螢幕右上角，單按 OK 顯示目前台號。尚未逐台驗證來源和音訊格式。

舊版的 `/etc/init.d/S99iptv.trial` 也會被 Buildroot 當作開機服務執行。新版會把它移到 `/etc/iptv/`；若舊播放器已在背景佔用 HDMI 音訊，請正常重啟一次。

v4 至 v12 的改動：

- eMMC（v12）：`install.sh` 也接受在寫到 eMMC 的 IPTV 映像上安裝（之前只認 SD 卡）。其餘內容和 v11 相同。
- 音量可以比原音量大，而且會記住（v10、v11）：用 `diag-level.sh` 在板子上量到廣播的聲音很小，7 個頻道平均約 -30 dB，峰值 -8 至 -14 dB，所以 v8 的最大音量（原音量）不夠大。現在 21 個值仍是每級 2.5 dB：0 是靜音，65（第 13 格）是原音量，85（第 17 格，+10 dB）是安裝後的音量，100 是 +17.5 dB。量到的節目在 +7.5 dB 以內沒有任何聲音被削掉，+10 dB 削掉 0.003%，+12.5 dB 削掉 0.04%；再往上沒有量過，最大聲的地方會破音。每次按音量鍵會把音量寫到 `/etc/iptv/volume`，下次開機第一次播放前由 `iptv-play` 用 `iptv-volume set 音量 裝置` 放回去。安裝時若刻度（`iptv.conf`）和已安裝的不同，音量會設回 85。
- 量測廣播音量（v10 起附帶）：`sh /tmp/iptv-update/diag-level.sh [頻道號...]` 不改任何設定、不停播放，每台約 20 秒，印出解碼後聲音的峰值、最響一秒、平均、最靜一秒（dB，0 dB 是輸出能承載的最大聲），以及音量在 70 至 100 各格時會被削掉（破音）的比例。預設量 1 2 3 4 5 122 123 台。
- 文字主控台（v9）：開機訊息的文字主控台是影像後面那一層，影像沒蓋滿螢幕時（例如帶魚屏的左右兩側）會看到它左上角閃爍的游標。`S99iptv start` 現在會清空它、隱藏游標，並用 `setlogcons 2` 把核心訊息改印到不顯示的第二個主控台；串口照常收到訊息。整卡映像 v4 起已內含。
- 音量鍵（v8）：HDMI 音效卡沒有可調的音量，所以用 ALSA 的 softvol。`/etc/alsa/conf.d/iptv.conf` 定義 `iptv:卡號` 這個輸出，`iptv-play` 改用它；`/usr/bin/iptv-volume up|down|get`（原始碼在 `volume/`）調整它的 `IPTV` 控制項，音量範圍和記憶見 v10、v11。螢幕右上角用 20 格顯示 3 秒。音量在換台後保持。安裝時會先用 `aplay` 試這個輸出，不行就不啟用，播放照舊走 `plughw`。整卡映像 v4 起已內含。
- 螢幕數字（v7）：`gst-launch-1.0` 沒有 OSD，映像裡也沒有字型庫，所以由 `/usr/bin/iptv-osd`（原始碼在 `osd/`，用 `osd/build.sh` 以映像的工具鏈編譯）把數字畫在影片上方的另一個顯示圖層，播放管線不變。輸入中的數字顯示 8 秒，台號顯示 5 秒。沒有這個程式或它出錯時，遙控器照常工作。安裝時 `verify.sh` 會顯示 `888` 並在它下面換 1、123、122、1 台，檢查畫面和數字的圖層。
- 電源鍵（v6）：遙控器電源鍵（鍵碼 116）停止播放並執行 `poweroff`。沒有功能的鍵只在 `/run/iptv.log` 記一行鍵碼。
- 換台時的綠畫面（v5）：在實機量到 1、2 台（H.264）每次進台解碼器輸出的第一幀都是未解碼的全綠畫面，123 台（HEVC）沒有。`iptv-play` 在 H.264 和未知編碼的頻道用 `identity drop-buffer-flags=discont` 丟掉這一幀。安裝結束時 `verify.sh` 會實際進台量一次，印出 `verify: OK` 或 `verify: FAILED`。
- 解碼錯誤的畫面（v4）：`iptv-play` 設定 `GST_MPP_DEC_DEFAULT_IGNORE_ERROR=0`，丟包後解碼器丟棄壞幀，畫面停在上一幀直到下一個關鍵幀，而不是顯示花塊。這對進台的綠畫面沒有作用。執行 `touch /etc/iptv/keep-error-frames` 後換台即可關閉。
- 播放器異常退出時，`iptv-remote` 會在 1 至 8 秒後重啟同一台。GStreamer 的警告和錯誤記在 `/run/iptv.log`，上一次服務的日誌保留在 `/run/iptv.log.old`。
- `/etc/init.d/S99iptv stop` 會按名稱結束所有 `iptv-remote`、`iptv-play`、`gst-launch-1.0` 和 `iptv-osd`，包括手動啟動的。
- 123 台（4K 8-bit）：v4 的播放方式在實機連續切換 20 次都有畫面。若再遇到一直黑屏，`playlist-update/diag-123.sh` 可在板上重複切換並抓出第一次失敗的現場。

如需回復到安裝前的腳本，先停止服務，然後用 `cp -p /usr/bin/iptv-play.trial /usr/bin/iptv-play` 和 `cp -p /etc/iptv/S99iptv.trial /etc/init.d/S99iptv` 還原，最後執行 `/etc/init.d/S99iptv start`。

## 目標板驗收（尤其是 1 GB）

1. 查 `ip addr`、`modetest -M rockchip`、`aplay -l`；確認 DHCP、HDMI connector/plane、HDMI ALSA PCM、`/dev/mpp_service` 和 IR input 都存在。
2. 查 `gst-inspect-1.0 mppvideodec`、`kmssink`、`udpsrc`、`rtpmp2tdepay`、`tsdemux`、`faad`、`mpg123audiodec`、`alsasink`。先播 1 台 H.264/MP3，再測 123 台 4K 8-bit，最後測 122 台 4K50 10-bit/AAC。下面是 122 台試播命令；把 `HDMI_CARD` 換成 `aplay -l` 列出的卡 ID。此命令是目標板驗收用，尚未實播驗證。

   ```sh
   gst-launch-1.0 -v \
     udpsrc address=239.3.1.245 port=2000 multicast-iface=eth0 \
     caps='application/x-rtp,media=video,clock-rate=90000,encoding-name=MP2T,payload=33' \
     ! rtpjitterbuffer latency=150 ! rtpmp2tdepay ! tsdemux name=d \
     d. ! queue ! h265parse ! mppvideodec ! kmssink driver-name=rockchip \
     d. ! queue ! aacparse ! faad ! audioconvert ! audioresample \
     ! alsasink device=plughw:CARD=HDMI_CARD,DEV=0
   ```

   若 10-bit 直接輸出失敗，檢查 `mppvideodec` 的輸出尺寸／格式選項後，試 `GST_MPP_DEC_DISABLE_NV12_10=1` 搭配 `mppvideodec width=1920 height=1080`。用 `-v` 確認協商成 NV12 且未退回軟解；實際轉換能力仍需板上驗證。
3. 1 GB 版要連播、反覆換台，再看 `/proc/meminfo` 的 `MemAvailable`、`CmaFree` 和 `dmesg` 的 OOM／MPP／RGA 分配錯誤。不能只用播放器 RSS 判斷容量。

已驗證：完整交叉編譯、GPT 與檔案系統檢查、QEMU 插件載入、實機 SD 開機及 HDMI 自播。第 122 台在 1080p 螢幕上切到 4 MiB UDP 接收緩衝後流暢試播逾一分鐘，期間 `RcvbufErrors` 未增加。尚未驗證：原生 4K HDMI 輸出、1 GB 長時間穩定性。
