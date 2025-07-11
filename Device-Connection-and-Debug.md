# 设备连接和调试

> 本指南详细介绍如何连接有道词典笔、进行调试和故障排除，以及优化开发工作流程。

## 🎯 调试环境概览

设备调试是开发过程中的重要环节，涉及：
- 🔗 **设备连接** - USB/网络连接管理
- 📱 **设备操作** - 文件传输、应用管理
- 🐛 **问题诊断** - 日志查看、性能监控
- ⚡ **开发工作流** - 快速部署和测试

## 📋 设备连接准备

### 检查设备支持

确认您的有道词典笔支持 ADB 调试：

```bash
# 查看连接的 USB 设备
lsusb

# 查看设备详细信息
adb shell getprop | grep -E "(model|brand|version)"
```

### 开发者选项配置

在词典笔上启用完整的开发者选项：

1. **基本调试选项**：
   - ✅ USB 调试
   - ✅ USB 安装
   - ✅ USB 调试（安全设置）

2. **高级调试选项**：
   - ✅ 保持唤醒状态
   - ✅ 允许模拟位置
   - ✅ 选择调试应用

3. **性能监控选项**：
   - ✅ 显示 CPU 使用情况
   - ✅ 显示 GPU 呈现模式分析
   - ✅ 严格模式

## 🔧 连接管理

### USB 连接优化

**使用高质量数据线**：
```bash
# 检查 USB 连接稳定性
adb devices

# 持续监控连接状态
watch -n 1 'adb devices'
```

**连接故障排除**：
```bash
# 重置 ADB 连接
adb kill-server
adb start-server

# 强制重新连接
adb disconnect
adb devices

# 检查 USB 端口
dmesg | tail -20
```

### 网络连接设置

启用 WiFi 调试以减少 USB 线限制：

```bash
# 通过 USB 首次连接
adb devices

# 启用网络 ADB
adb tcpip 5555

# 获取设备 IP 地址
adb shell ip route | grep wlan

# 通过网络连接（替换为实际 IP）
adb connect 192.168.1.100:5555

# 验证连接
adb devices
```

### 多设备管理

如果连接多个设备：

```bash
# 列出所有设备
adb devices

# 指定设备执行命令
adb -s device_id shell command

# 设置默认设备
export ANDROID_SERIAL=device_id
```

## 📱 设备操作进阶

### 文件系统探索

```bash
# 查看系统分区
adb shell mount

# 查看存储使用情况
adb shell df -h

# 浏览重要目录
adb shell ls -la /system/
adb shell ls -la /data/
adb shell ls -la /userdisk/
adb shell ls -la /sdcard/
```

### 系统信息收集

```bash
# 设备基本信息
adb shell getprop ro.product.model
adb shell getprop ro.build.version.release
adb shell getprop ro.build.fingerprint

# 硬件信息
adb shell cat /proc/cpuinfo
adb shell cat /proc/meminfo
adb shell cat /proc/version

# 存储信息
adb shell dumpsys diskstats
adb shell vdc volume list
```

### 进程和服务管理

```bash
# 查看运行进程
adb shell ps aux

# 查看系统服务
adb shell service list

# 监控特定进程
adb shell top -p $(adb shell pidof your_app)

# 查看内存使用
adb shell dumpsys meminfo
```

## 🐛 应用调试

### 应用生命周期管理

```bash
# 安装应用
adb install app.apk

# 启动应用
adb shell am start -n com.package.name/.MainActivity

# 停止应用
adb shell am force-stop com.package.name

# 清除应用数据
adb shell pm clear com.package.name

# 卸载应用
adb uninstall com.package.name
```

### 日志监控

**实时日志查看**：
```bash
# 查看所有日志
adb logcat

# 过滤特定标签
adb logcat -s YourTag

# 过滤特定进程
adb logcat --pid=$(adb shell pidof com.your.app)

# 按优先级过滤
adb logcat *:E  # 只显示错误
adb logcat *:W  # 显示警告及以上
```

**日志导出和分析**：
```bash
# 导出日志到文件
adb logcat -d > logcat.txt

# 清除日志缓冲区
adb logcat -c

# 查看日志缓冲区信息
adb logcat -g
```

### 性能监控

**CPU 使用情况**：
```bash
# 查看 CPU 使用率
adb shell top

# 查看特定应用 CPU 使用
adb shell dumpsys cpuinfo | grep your_app
```

**内存监控**：
```bash
# 查看系统内存
adb shell cat /proc/meminfo

# 查看应用内存使用
adb shell dumpsys meminfo com.your.app

# 监控内存变化
watch -n 1 'adb shell dumpsys meminfo com.your.app | grep TOTAL'
```

**网络监控**：
```bash
# 查看网络统计
adb shell cat /proc/net/dev

# 监控网络连接
adb shell netstat -an

# 查看防火墙规则
adb shell iptables -L
```

## 🔍 Miniapp 专用调试

### 应用文件管理

```bash
# 查看 miniapp 安装位置
adb shell find /data -name "*miniapp*" 2>/dev/null
adb shell find /userdisk -name "*miniapp*" 2>/dev/null

# 查看应用数据目录
adb shell ls -la /data/data/com.miniapp.package/

# 备份应用数据
adb pull /userdisk/Favorite/miniapp_data/ ./backup/
```

### 配置文件管理

```bash
# 查看配置文件
adb shell cat /userdisk/miniapp/config.json

# 修改配置（小心操作）
adb shell "echo 'new_config' > /userdisk/miniapp/config.json"

# 重置配置
adb push default_config.json /userdisk/miniapp/config.json
```

### 数据库调试

```bash
# 查找 SQLite 数据库文件
adb shell find /userdisk -name "*.db" 2>/dev/null

# 导出数据库进行分析
adb pull /userdisk/miniapp/database.db ./debug/

# 在本地分析数据库
sqlite3 debug/database.db ".tables"
sqlite3 debug/database.db ".schema"
```

## 🚀 开发工作流优化

### 快速部署脚本

创建自动化部署脚本 `deploy.sh`：

```bash
#!/bin/bash
# 快速部署脚本

echo "开始部署 miniapp..."

# 编译项目
./tools/build.sh

# 检查编译结果
if [ ! -f "dist/miniapp.amr" ]; then
    echo "❌ 编译失败"
    exit 1
fi

# 检查设备连接
if ! adb devices | grep -q "device"; then
    echo "❌ 设备未连接"
    exit 1
fi

# 卸载旧版本
adb shell miniapp_cli uninstall com.miniapp.package 2>/dev/null

# 上传新版本
echo "📤 上传应用..."
adb push dist/miniapp.amr /userdisk/Favorite/miniapp.amr

# 安装应用
echo "📱 安装应用..."
adb shell miniapp_cli install /userdisk/Favorite/miniapp.amr

# 启动应用
echo "🚀 启动应用..."
adb shell miniapp_cli launch com.miniapp.package

echo "✅ 部署完成"
```

### 日志监控脚本

创建日志监控脚本 `monitor.sh`：

```bash
#!/bin/bash
# 日志监控脚本

# 清除旧日志
adb logcat -c

# 启动实时监控
adb logcat -s "MiniApp:*" | while read line; do
    echo "[$(date '+%H:%M:%S')] $line"
done
```

### 调试信息收集脚本

创建调试信息收集脚本 `debug_info.sh`：

```bash
#!/bin/bash
# 调试信息收集脚本

DEBUG_DIR="debug_$(date +%Y%m%d_%H%M%S)"
mkdir -p $DEBUG_DIR

echo "📊 收集调试信息..."

# 设备基本信息
adb shell getprop > $DEBUG_DIR/device_props.txt

# 系统信息
adb shell cat /proc/cpuinfo > $DEBUG_DIR/cpuinfo.txt
adb shell cat /proc/meminfo > $DEBUG_DIR/meminfo.txt

# 进程信息
adb shell ps aux > $DEBUG_DIR/processes.txt

# 日志信息
adb logcat -d > $DEBUG_DIR/logcat.txt

# 存储信息
adb shell df -h > $DEBUG_DIR/storage.txt

# 应用信息
adb shell pm list packages | grep miniapp > $DEBUG_DIR/miniapp_packages.txt

echo "✅ 调试信息已保存到 $DEBUG_DIR/"
```

## 🔧 高级调试技巧

### 使用 GDB 调试

如果需要调试 C++ 代码：

```bash
# 在设备上启动 gdbserver
adb shell gdbserver :1234 /path/to/your/binary

# 在开发机上连接
gdb your_binary
(gdb) target remote :1234
(gdb) continue
```

### 性能分析

```bash
# 使用 strace 跟踪系统调用
adb shell strace -p $(adb shell pidof your_app)

# 使用 ltrace 跟踪库调用
adb shell ltrace -p $(adb shell pidof your_app)
```

### 网络调试

```bash
# 抓取网络包
adb shell tcpdump -i wlan0 -w /sdcard/capture.pcap

# 下载到本地分析
adb pull /sdcard/capture.pcap
wireshark capture.pcap
```

## ✅ 调试检查清单

在开始调试前，确认：

- [ ] 设备已正确连接并授权
- [ ] USB 调试已启用
- [ ] 开发者选项已配置
- [ ] ADB 连接稳定
- [ ] 应用已正确安装
- [ ] 日志级别设置正确
- [ ] 存储空间充足
- [ ] 网络连接正常

## 🚀 下一步

掌握设备调试后，请继续：
- **[Miniapp 安装部署](Installation-and-Deployment)** - 学习应用的安装和管理
- **[常见问题解决](Troubleshooting)** - 解决开发中的常见问题

## ❗ 常见调试问题

### 问题1：设备连接不稳定

**解决方案**：
```bash
# 检查 USB 线质量
# 尝试不同的 USB 端口
# 更新 ADB 版本
adb version

# 检查系统日志
dmesg | grep -i usb
```

### 问题2：应用无法启动

**解决方案**：
```bash
# 查看详细启动日志
adb logcat -c
adb shell am start -n com.package.name/.MainActivity
adb logcat -d | grep -E "(FATAL|ERROR)"

# 检查权限问题
adb shell dumpsys package com.package.name | grep permission
```

### 问题3：日志信息不完整

**解决方案**：
```bash
# 增加日志缓冲区大小
adb logcat -G 16M

# 启用详细日志
adb shell setprop log.tag.YourTag VERBOSE
```

### 问题4：性能监控数据异常

**解决方案**：
```bash
# 重置性能监控
adb shell dumpsys package com.package.name | grep stopped

# 强制重启应用
adb shell am force-stop com.package.name
adb shell am start -n com.package.name/.MainActivity
```

---

**需要帮助？** 查看 [常见问题解决](Troubleshooting) 获取更多调试技巧和解决方案。
