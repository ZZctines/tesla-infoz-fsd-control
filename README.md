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
# 变量（按需）
# 详见 patches.txt 里的逐条 dd 命令（需要副本存在）
# 1) 若副本不存在先复制：cp -f <原库> <副本> && chmod 644 <副本>
# 2) 按 patches.txt 逐条执行 dd（每条带 od 校验）
# 3) 挂载：umount -l <原路径>; mount --bind <副本> <原路径>;
#          mount -o remount,bind,exec,nosuid,nodev <原路径>
# 4) 重启：`sv restart qtcar`
```

## 回退

```bash
# umount -l <原路径> && 重启服务（恢复原厂）；或用原字节 dd 写回副本
```

## 说明

- 只改 `/var/car-menu/*.patch` 副本 + bind，不动 `/usr` 原件；重启/断电后挂载消失。
- 完整逐条命令见 `patches.txt`（每项带原字节 od 校验与 dd 写入）。
- 该文件由《改动大全-实车执行-2026-12-23.txt》按项目拆出，保持原偏移与字节。
