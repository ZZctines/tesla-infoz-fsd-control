# FSD 控制权

适用固件：Tesla INFOZ 2026.26.200.11（x86_64）

## 作用

让车机认为本车拥有 FSD 控制权。

## 改动项

| 函数 / 位置 | 作用 |
|---|---|
| VehicleUtils::hasFSDControl() 恒 true | `hasFSDControl()` 恒返回 true，车机 UI 与逻辑认为 FSD 控制权始终可用。 |

## 涉及文件与服务

- 文件：`/usr/tesla/UI/lib/libQtCarGUI.so.1.0.0`（副本 `/var/car-menu/libGUI.patch`）
- 服务：`sv restart qtcar`

## 安装（实车，root）

```bash
export PATH=/bin:/usr/bin:/sbin:/usr/sbin:/usr/local/bin
# 1) 若副本不存在先复制：cp -f <原库> <副本> && chmod 644 <副本>
# 2) 按 patches.txt 逐条执行 dd（每条带 od 校验）
# 3) 挂载：umount /<原路径>; mount --bind <副本> <原路径>;
#          mount -o remount,bind,exec,nosuid,nodev <原路径>
# 4) 重启：`sv restart qtcar`
```

## 校验（安装后）
```bash
od -An -tx1 -j 63995552 -N 16 /var/car-menu/libGUI.patch | tr -d ' \n'; echo
# 期望：b801000000c390909090909090909090
od -An -tx1 -j 63995552 -N 16 /usr/tesla/UI/lib/libQtCarGUI.so.1.0.0 | tr -d ' \n'; echo
# 已 bind 时同期望；未 bind 是原字节 415741564155415455534883ec486448
```

## 回退
```bash
umount /usr/tesla/UI/lib/libQtCarGUI.so.1.0.0 && sv restart qtcar
# 或写回原字节：printf '\x41\x57\x41\x56\x41\x55\x41\x54\x55\x53\x48\x83\xec\x48\x64\x48' | dd of=/var/car-menu/libGUI.patch bs=1 seek=63995552 conv=notrunc
```

## 说明

- 只改 `/var/car-menu/*.patch` 副本 + bind，不动 `/usr` 原件；重启/断电后挂载消失。
- 完整逐条命令见 `patches.txt`（每项带原字节 od 校验与 dd 写入）。
