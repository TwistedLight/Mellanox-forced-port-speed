# Mellanox-forced-port-speed
Mellanox 迈洛斯网卡端口速率强制
ConnectX端口速率修改器 - Hushhh嘘 v1.1 Windows版本
用于各类残血光模块及线缆，可以方便的锁定速率来启用残血光模块线缆

使用方法：
1. 右键“ConnectX端口速率修改器”，选择“以管理员身份运行”。
2. 程序检测本机 WinMFT，并读取 mst status 和 mst status -v 的设备识别号。
3. 选择网卡和端口。双口网卡只有实际检测到 .1 端口时才会显示第二口。
4. 选择速率。程序会结合 PTYS、端口能力、线缆能力和 WinMFT 参数自动置灰不可用速率。
5. 点击“应用”并确认。以 ConnectX-4 双口 10G 为例，程序会依次执行：
   mlxlink -d mt4115_pciconf0 --speeds 10G --link_mode_force
   mlxlink -d mt4115_pciconf0.1 --speeds 10G --link_mode_force
   mlxlink -d mt4115_pciconf0 --port_state TG
   mlxlink -d mt4115_pciconf0.1 --port_state TG
6. 程序会等待链路恢复并回读实际状态。日志页可复制完整输出，F5 可重新检测。

强制速率会关闭自动协商，TG 会重启端口，网络可能中断。远程管理请保留备用连接。对端、模块、线缆或通道数不匹配时，链路可能无法恢复。56G 在本程序中始终置灰，因为 mlxlink 不支持 56G FORCE 模式。

程序在 Program Files 和 Program Files (x86) 中查找 Mellanox\WinMFT、NVIDIA Corporation\WinMFT、NVIDIA\WinMFT 或 WinMFT 目录。程序不包含 NVIDIA WinMFT 或网卡驱动。
