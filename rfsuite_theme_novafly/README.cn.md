# 用于 Rotorflight 仪表盘的 NovaFly 主题（EdgeTX，TX16S）

[English](README.md) | [Deutsch](README.de.md) | [Español](README.es.md) | [Français](README.fr.md) | [Italiano](README.it.md) | [Nederlands](README.nl.md) | 简体中文

NovaFly 座舱，作为 Rotorflight Suite for EdgeTX（RFSuite）仪表盘的主题；它后面还有一个页面：BANK，用来读取、调整并保存你正在飞的那个组的旋翼转速。

![飞行中的座舱](images/07_cockpit_flight.png)

## 你需要什么

- RadioMaster TX16S MK3，EdgeTX 2.12.5（主题按 800 x 480 绘制）
- SD 卡上装有 RFSuite：最新的 snapshot 版本，下载地址 https://github.com/rotorflight/rotorflight-lua-edgetx-suite/releases
- 飞控上装有 Rotorflight 4.6 或更新版本

## 安装

1. 从本仓库的文件夹 `rfsuite_theme_novafly` 中取出 ZIP 并解压。把文件夹 `novafly` 复制到遥控器的 SD 卡：

   `SCRIPTS/RFSUITE/user/dashboard/novafly/`

2. 重启遥控器。

3. 按 **SYS**，在 Apps 下启动 **RFSuite**。

   ![Apps](images/01_system_rotorflight.png)

4. 打开 **Settings**。

   ![Rotorflight 菜单](images/02_rotorflight_menu.png)

5. 打开 **Dashboard**。

   ![Settings](images/03_settings_dashboard.png)

6. 打开 **Theme**。

   ![Dashboard](images/04_dashboard_theme.png)

7. 在 **Theme** 处选择 **NovaFly**。点顶部的保存图标保存。

   ![Theme](images/05_theme_novafly.png)

8. 回到 **Dashboard**，打开 **Settings**。

   ![Dashboard](images/15_dashboard_settings.png)

   NovaFly 在这里有自己的图块。打开 **NovaFly**。

   ![Settings](images/16_theme_tiles.png)

   在 **Colour** 处选择座舱的颜色。点顶部的保存图标保存，并用 **Yes** 确认。

   ![NovaFly](images/17_novafly_colour.png)

9. 把小部件 RFSuite 放到一个页面上。如果它已经在你的某个页面上，跳过这一步。按 **TELE**：页面设置打开。点顶部的 **+**，然后点 **Add Screen**。

   ![Add Screen](images/12_add_screen.png)

   在 **Layout** 处选择 **App mode**。

   ![Layout](images/13_layout_app_mode.png)

   点 **Setup widgets**，再点空白区域。选择 **RFSuite**。

   ![Select widget](images/14_select_widget.png)

回到带有 RFSuite 小部件的页面。这是地面上的座舱：

![地面上的座舱](images/06_cockpit_ground.png)

用手指按住屏幕：座舱进入全屏。看起来一样，但只有在全屏时它才接受点按。长按 **RTN** 退出全屏。

## 座舱

它只负责显示。所有数值都来自 RFSuite 的遥测，不会改动 RFSuite 里的任何东西。

表盘上的旋翼转速、电池电压和电量、BEC 电压、遥控器电池、电流、电调和 MCU 温度、RT 负载、信号链路（RSSI 和 VFR）、已解锁或已上锁、当前的组和速率、飞行计时和模型名称。

- **飞行计时。** 大时钟是 RFSuite 的飞行时间。模型解锁期间它在计时；上锁之后，保留上一次飞行的时间。它下面的三行是 NovaFly 的其他时钟；主题不填写它们。
- **电池。** 百分比由单节电压算出：每节 3.5 V 为 0 %，4.2 V 为 100 %。
- **RT。** 飞控的实时负载。如果飞控不发送它，这里显示 CPU 和 CPU 负载。
- **VFR。** 使用 ELRS 时，VFR 后面显示的是链路质量（RQly）。

在全屏的座舱上你可以做三件事：

- **颜色。** 在地面上，按住顶部中间的标题栏。每按住一次，会响一声并切换到十种颜色中的下一种。颜色按模型分别记住。
- **快捷菜单。** 点按显示解锁状态的区域，打开 RFSuite 的快捷菜单。
- **BANK。** 点按 **BANK | RATE** 区域，打开页面 BANK。

## BANK

点按座舱上的 **BANK | RATE** 区域。BANK 读取飞控当前所在的组。

![BANK，已读取组 1](images/08_bank_read.png)

数字是该组的旋翼转速。根据飞控的定速（governor）模式，它是以 rpm 表示的旋翼转速，或以 % 表示的最大油门。旋翼转动时，当前组显示此刻的旋翼转速。主题不填写下面的两行（- 和 +）。其他组显示 NOT READ，直到你用遥控器上的组开关切换到它们。

点按当前组。数字旁边出现减号和加号。

![BANK，减号和加号](images/09_bank_chosen.png)

每点一次，数值改变一步（旋翼转速为 10 rpm）。改动过的数值是黄色的，SAVE 变成绿色。

![BANK，数值已改动](images/10_bank_changed.png)

点 **SAVE**。主题通过 RFSuite 写入该组的定速配置（governor profile），回读并比较，把它写入 EEPROM，再读一次。四个绿色方块和一声提示音表示：已保存并已核对。

![BANK，已保存](images/11_bank_saved.png)

BANK 不做的事：

- 模型解锁时它不读也不写。它显示 "Model is armed. Disarm first."，什么都不会发出。
- 解锁状态未知时它不写。
- 如果飞控接受的数值与写入的不同，它不会说已保存。旧的配置被写回，屏幕显示 "Read-back differs. NOT confirmed as saved."

**BACK** 或 **RTN** 键关闭 BANK，座舱重新出现。如果与直升机的链路丢失，BANK 会自己关闭。

## 说明

- **飞行阶段的切换。** 每次飞行阶段切换时，RFSuite 都会重建页面：定速器开始工作或油门升到 35 % 以上时，飞行后上锁时，以及之后再次解锁时。这时屏幕会黑大约一秒。BANK 保留它已读取的内容。
- **遥控器上的油门。** 主题不改动你遥控器上的任何东西。如果你用飞控里的定速器飞行，遥控器上的油门在每个组里都必须是固定值，不能跟随螺距摇杆。在遥控器上复制模型时，油门曲线也会被一起复制：这样最大负螺距就可能让电机停转。

## 语言

德语、英语、西班牙语、法语、意大利语、荷兰语和简体中文。主题跟随遥控器的语言。用词与 NovaFly 中的相同。遥控器是其他语言时，主题显示英语。

## 许可证

GPLv3，与 RFSuite 相同。
