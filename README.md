# 影票自助售票机（buymovie_arm）

基于 **ARM6818 + Embedded Linux + LVGL 8.3** 的影院自助售票机，运行在带电阻触摸屏的 800×480 开发板上。

## 技术栈

C · LVGL 8.3 · Linux framebuffer 直驱 / evdev · TCP Socket · pthread · CMake（arm-linux-gcc 交叉编译）· 巴法云 IoT

## 核心功能 / 亮点

- 实现了 LVGL 直驱 framebuffer + evdev 的触摸售票 UI，13 个页面完整购票闭环：选电影 → 选场次座位 → 卖品加购 → 确认下单 → 支付出票 → 查看订单 / 充值 / 订单查询
- 实现了自研 TCP 文本协议的支付服务器（C 语言迭代式实现，短连接）：扣款 / 充值 / 余额查询，余额表落盘持久化，服务器重启不丢账
- 实现了多台售票机共享账号：注册账号通过 `SYNC` 备份到支付服务器，其他板子用 `ACCS` 拉取后即可登录
- 解决了网络请求卡死 UI 的问题：socket 非阻塞 connect + select 超时，支付 / 充值失败可安全回退
- 解决了重复售票问题：已售座位持久化到 `sold_seats.txt`，再次进入选座页自动置灰不可选
- 解决了嵌入式 UI 卡顿问题：天气刷新、巴法云消息接收、心跳保活、LED 流水灯全部放到后台线程，与 LVGL 主循环隔离

## 演示视频

[点击观看完整演示（B 站）](https://www.bilibili.com/video/BV1yyaR6CEps/)

## 目录结构

```
.
├── main.c                程序入口：LVGL 初始化、后台线程、主循环
├── UI/                   页面与业务逻辑（13 个页面、选座、支付、卖品、订单等）
├── pay_server.c          支付 / 充值服务器（独立进程，PC 或局域网主机运行）
├── lvgl/ lv_drivers/     LVGL 8.3 与 lv_drivers 源码
├── lv_conf.h lv_drv_conf.h
├── simfang.c/.ttf        中文字库（按用字子集化后编入）
└── CMakeLists.txt
```

## 快速启动

**前置条件**：Ubuntu / WSL、`arm-linux-gcc` 交叉编译工具链（`CMakeLists.txt` 默认路径 `/usr/local/arm/5.4.0/usr/bin/`，不同版本请改 `CMAKE_C_COMPILER` / `CMAKE_CXX_COMPILER`）、CMake ≥ 3.28。

```bash
# 1) 交叉编译售票机客户端（ARM6818 板端运行）
mkdir build && cd build
cmake ..
make -j8

# 2) 单独编译支付服务器（PC / 局域网主机运行）
gcc pay_server.c -o pay_server
./pay_server          # 默认 TCP 8888，可 ./pay_server 9000 指定端口
```

客户端顶部的 `PAY_SERVER_IP` / `PAY_SERVER_PORT` 指向支付服务器地址；板端运行需要 framebuffer + evdev 触摸设备（无需 X11 / Wayland）。

## 截图

| 主界面 | 选座（已售置灰） |
|:---:|:---:|
| ![主界面](https://github.com/user-attachments/assets/5c2d326f-4072-47b2-bf7b-c98258488ebe) | ![选座](https://github.com/user-attachments/assets/34aafb0e-e733-4bea-8e10-4bf70aa3cd9d) |

| 卖品 | 支付成功 |
|:---:|:---:|
| ![卖品](https://github.com/user-attachments/assets/0d8e2873-bf46-44b2-bcee-81f5981f18ee) | ![支付](https://github.com/user-attachments/assets/7df8e57b-4839-44d8-a335-a3fde9ffb73a) |


| 充值 | 订单 |
|:---:|:---:|
| ![充值](https://github.com/user-attachments/assets/ff094438-c8e5-4a0e-ae58-d7cd980d132b) | ![订单](https://github.com/user-attachments/assets/16f45783-0de9-4198-a09a-d1e46f693902) |

<details>
<summary>更多：配置说明与通信协议</summary>

### 配置说明

| 配置项 | 位置 | 说明 |
| --- | --- | --- |
| 支付服务器地址 | `UI/ui_event.c` 顶部 `PAY_SERVER_IP` / `PAY_SERVER_PORT` | 改成运行支付服务器的 PC / 主机 IP 和端口 |
| 巴法云接入 | `main.c` 中 `bemfa_Client()` 调用处的 `uid` 与 `topic` | 订阅 `deng` 主题，用于消息下发与 LED 控制 |
| 显示分辨率 | `main.c` 中 `hor_res` / `ver_res` | 默认 800×480，按屏改 |
| 新用户默认余额 | `pay_server.c` 中 `DEFAULT_BALANCE` | 默认 1000 元 |
| 影厅座位数 | `UI/ui_event.c` 中 `SEAT_ROWS` / `SEAT_COLS` | 默认 5×10 |

### 通信协议（售票机 ↔ 支付服务器）

TCP 明文协议，每条命令以 `\n` 结尾，服务器逐条应答：

| 客户端发送 | 服务器回复 | 说明 |
| --- | --- | --- |
| `PAY:用户名:金额` | `OK` / `NO` | 扣款，余额不足回 `NO` |
| `RECHARGE:用户名:金额` | `OK` | 充值 |
| `BALANCE:用户名` | `BAL:当前余额` | 查询余额 |
| `SYNC:用户名:密码` | `OK` | 备份账号到服务器 |
| `ACCS` | 逐行 `ACC:用户名:密码`，最后 `ACC_END` | 拉取全部备份账号 |
| 其他 | `ERR` | 未知命令 |

</details>
