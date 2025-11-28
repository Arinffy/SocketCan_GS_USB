# SocketCan_GS_USB
## INFO 
When a general CAN device is mounted, it typically includes both ACM (Abstract Control Model) and GS (Gadget Serial) drivers. The ACM driver is pre-installed in most devices, but the GS driver is not pre-installed in some embedded devices.
 - The ACM driver is commonly used for serial communication interfaces (like USB-to-serial adapters)
 - while the GS driver specifically refers to the gs_usb module for SocketCAN-compatible USB CAN adapters. 
 - In embedded systems (e.g., certain ARM-based boards or IoT devices), the GS driver may need to be manually compiled and loaded as a kernel module, as it's not always included in the default kernel image, unlike the more ubiquitous ACM driver. 

## Use
```bash
# build
make clean
rm -f *.o *.ko *.mod.*
make
# load
modprobe can_dev can
insmod gs_usb.ko
```
## Ckeck
```bash
# 检查状体
ip -details link show can1
# 监听
candump can4
# 发送
cansend can4 123#1122334455667788
# 反汇编查看当前代码
objdump -d gs_usb.o | grep -A 20 "<gs_usb_init>"
strings gs_usb.ko | grep "GS_USB"
```
## Forever
```bash
# 创建systemd服务文件
sudo nano /etc/systemd/system/can4-setup.service
## --> 添加以下内容
[Unit]
Description=Configure can4 interface
After=network.target

[Service]
Type=oneshot
ExecStart=/bin/sh -c '/bin/ip link set can4 down && /bin/ip link set can4 type can bitrate 500000 && /bin/ip link set can4 up'
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
## <--
# 启动服务
sudo systemctl enable can4-setup.service
sudo systemctl start can4-setup.service
# 监控错误计数
watch -n 1 'cat /sys/class/net/can4/statistics/{rx_errors,tx_errors} && cat /sys/class/net/can4/statistics/{rx_packets,tx_packets}'
# 检查详细的CAN状态
cat /proc/net/can/stats
# 检查服务状态
sudo systemctl status can4-setup.service
# 查看服务日志
sudo journalctl -u can4-setup.service
# 检查服务是否启用
sudo systemctl is-enabled can4-setup.service
```
## Cite
1. https://github.com/HubertD/socketcan_gs_usb
2. https://new.agilex.ai/raw/upload/20231222/SCOUT%20MINI%20Pro%20%E7%A7%91%E7%A0%94%E6%95%99%E8%82%B2%E5%A5%97%E8%A3%85%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C_40820.pdf