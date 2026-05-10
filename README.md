# Huawei Matebook 14s / 16s soundcard fix for Ubuntu / Fedora

## Problem

The headphone and speaker channels are mixed up in the sound card driver for Linux distributions.

When headphones are connected, the system considers that sound should be output from the speakers. When the headphones are off, the system tries to output sound through them.

### Problem details (found [here](https://github.com/thesofproject/linux/issues/3350#issuecomment-1301070327))

Looks like there is some weird hardware design, because from my prospective, the interesting widgets are:
* 0x01 - Audio Function Group
* 0x10 - Headphones DAC (really both devices connected here)
* 0x11 - Speaker DAC
* 0x16 - Headphones Jack
* 0x17 - Internal Speaker

And:

* widgets 0x16 and 0x17 simply should be connected to different DACs 0x10 and 0x11, but Internal Speaker 0x17 ignores the connection select command and use the value from Headphones Jack 0x16.
* Headphone Jack 0x16 is controlled with some weird stuff so it should be enabled with GPIO commands for Audio Group 0x01.
* Internal Speaker 0x17 is coupled with Headphone Jack 0x16 so it should be explicitly disabled with EAPD/BTL Enable command.

## Solution

A daemon has been implemented that monitors the connection/disconnection of headphones and accesses the sound card device in order to switch playback to the right place.

## Install

```bash
bash install.sh
```

## Daemon control commands
```bash
systemctl status huawei-soundcard-headphones-monitor
systemctl restart huawei-soundcard-headphones-monitor
systemctl start huawei-soundcard-headphones-monitor
systemctl stop huawei-soundcard-headphones-monitor
```

## Environment

This fix definitely works under Ubuntu 22.04 and Fedora 39 for laptop model Huawei MateBook 14s.

```bash
$ inxi -F
System:
  Host: smorenbook Kernel: 5.15.0-78-generic x86_64 bits: 64
    Desktop: GNOME 42.9 Distro: Ubuntu 22.04.3 LTS (Jammy Jellyfish)
Machine:
  Type: Laptop System: HUAWEI product: HKF-WXX v: M1010
    serial: <superuser required>
  Mobo: HUAWEI model: HKF-WXX-PCB v: M1010 serial: <superuser required>
    UEFI: HUAWEI v: 1.06 date: 07/22/2022
```

原 github 地址：https://github.com/maksimetny/huawei-linux-sound-fix
在原来基础上修改了一些地方

修改记录如下：
 1. 轮询间隔 0.3s → 2s
  0.3 秒对人来说没有任何意义，2
  秒检测一次插拔完全足够，但资源消耗降了 6 倍。

  2. service 加 After=sound.target
  原版没有任何启动依赖，可能在音频驱动没加载完就启动了。加这个
  不改变行为，只是让启动顺序更合理。

  3. service 加 RestartSec=5
  原版 Restart=always
  没有重启间隔，如果脚本崩溃会立刻无限重启。加 5
  秒间隔防止这种情况。

  这三处都是小改动，不碰核心逻辑。
                                                   

  Read 2 files (ctrl+o to expand)

● Update(code/huawei-linux-sound-fix/huawei-soundcard-headphone
        s-monitor.sh)
  ⎿  Added 1 line, removed 1 line
      91          old_status=$status
      92      fi
      93  
      94 -    sleep .3                                  
      94 +    sleep 2                                   
      95  done

● Update(code/huawei-linux-sound-fix/huawei-soundcard-headphone
        s-monitor.service)
  ⎿  Added 2 lines
       1  [Unit]
       2  Description=Huawei soundcard headphones monito
          r
       3 +After=sound.target                            
       4  
       5  [Service]
       6  ExecStart=/usr/local/bin/huawei-soundcard-head
          phones-monitor.sh
       7  Restart=always
       8 +RestartSec=5                                  
       1  [Unit]
       2  Description=Huawei soundcard headphones monitor
       3 +After=sound.target                                                                                             
       4  
       5  [Service]
       6  ExecStart=/usr/local/bin/huawei-soundcard-headphones-monitor.sh
       7  Restart=always
       8 +RestartSec=5                                                                                                   
       9  User=root
      10  
      11  [Install]
