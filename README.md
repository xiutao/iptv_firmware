# Firefly ROC-RK3576-PC 有線 IPTV SD 卡映像

給 **Firefly ROC-RK3576-PC** 用的整卡映像。映像是這一個壓縮檔：

`firefly-rk3576-iptv-sd-v4.rar`

解壓後是 `firefly-rk3576-iptv-sd-v4.img`（501 MiB）。SHA-256：

`f5511d69173de0f9b2c89c793bba6f8abcceda2088075db2462dfacc70c264a8`

## 寫入 SD 卡

用 Rufus 選讀卡器裡的 SD 卡，選這個 `.img`。若詢問寫入模式，選 **DD**。關機後插卡，再上電。

這塊板沒有開機跳針。U-Boot 先找 SD 卡，再找 eMMC。插著這張卡就從卡開機；拔掉卡則回到 eMMC 上原來的系統。

## 開機後

網路線接上、能收到 IPTV 時，開機會播第 1 台。換台、音量和關機都用紅外遙控器，見下面。這些都已經在映像裡，刷完不用再裝別的包。

## 遙控器

中國聯通這支遙控器，紅外接收頭是 HX1838B。

![中國聯通遙控器](images/remote.png)

![HX1838B 紅外接收頭](images/hx1838b.png)

接收頭的 VCC 接 5 V 或 3.3 V 都可以，三根線接到板子 J1，訊號是 GPIO：

| 接收頭 | 板子 J1 |
|---|---|
| VCC | Pin 11 |
| DO | Pin 19 |
| GND | Pin 6 |

已接上的鍵：

- 數字鍵再按確定：換到該台。最多 3 位，`011` 再按確定是第 11 台，台號按清單順序。超過 8 秒沒按確定，這組數字作廢。只按確定，顯示目前台號。
- 頻道+ / 頻道-：下一台、上一台。
- 音量+ / 音量-：調音量。關掉再開會記住。
- 電源鍵：關機。要再看，斷電後重新上電。

畫面上會顯示正在輸入的數字，以及換台後的台號。

## 更換頻道表

頻道表在板上的 `/etc/iptv/channels.m3u`，這張卡的根目錄可寫，換表不用重刷。台號是清單裡 `rtp://` 或 `udp://` 位址的順序，不是 `tvg-id`。其它行會被略過。

板上沒有 SSH。把新的 `channels.m3u` 放在 FAT32 USB 隨身碟根目錄，從串口執行（先用 `cat /proc/partitions` 確認 USB 是 `/dev/sda1`）：

```sh
mkdir -p /mnt/iptv-usb
mount -t vfat -o ro /dev/sda1 /mnt/iptv-usb
/etc/init.d/S99iptv stop
cp /mnt/iptv-usb/channels.m3u /etc/iptv/channels.m3u.new
chmod 644 /etc/iptv/channels.m3u.new
mv /etc/iptv/channels.m3u.new /etc/iptv/channels.m3u
/etc/init.d/S99iptv start
umount /mnt/iptv-usb
```

遙控器啟動時就把台數記住了，所以要先停再換、換完再啟動。只覆蓋檔案而不重啟的話，CH+ / CH- 和數字鍵仍按舊的台數計算。
