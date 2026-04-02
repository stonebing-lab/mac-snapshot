# macOS 系统备份与快照指南

本文档记录 macOS APFS 快照和 Time Machine 备份的常用命令和最佳实践。

---

## 📸 已创建的快照

| 日期 | 快照名称 | 备注 |
|------|----------|------|
| 2026-04-02 20:14:44 | `2026-04-02-201444` | 手动创建 |

---

## 🔧 常用命令

### 创建快照
```bash
tmutil localsnapshot
```

### 查看现有快照
```bash
tmutil listlocalsnapshots /
```

### 删除指定快照
```bash
tmutil deletelocalsnapshots 2026-04-02-201444
```

### 删除所有快照（自动清理）
```bash
tmutil thinlocalsnapshots / 10000000000 4
```

---

## 🔄 恢复方法

1. 重启进入 Recovery 模式（开机按 `Cmd+R` 或开机键长按）
2. 选择「从 Time Machine 备份恢复」
3. 选择本地快照进行恢复

---

## 📋 备份方案对比

| 方案 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| **APFS Snapshot** | 瞬间创建、不占额外空间、本地存储 | 磁盘满会自动删除、不是异地备份 | 系统更新前快速回滚 |
| **Time Machine** | 增量备份、可恢复单文件、支持外接硬盘/NAS | 需要额外存储空间 | 长期完整备份 |
| **Carbon Copy Cloner** | 可启动克隆、完整系统镜像 | 需要外接硬盘、付费软件 | 灾难恢复 |

---

## ✅ 建议配置

**组合方案：** APFS Snapshot + Time Machine

- Snapshot 用于短期回滚（系统更新、重大改动前）
- Time Machine 用于长期备份到外接硬盘或 NAS

---

## 💻 当前电脑配置

| 项目 | 配置 |
|------|------|
| 型号 | MacBook Pro (MacBookPro16,1) |
| 处理器 | Intel Core i9 8核 2.4 GHz |
| 内存 | 32 GB |
| 系统 | macOS 26.0.1 (Build 25A362) |
| 序列号 | C02FP49TMD6T |

---

## 📝 更新日志

- 2026-04-02: 初始版本，添加快照指南和电脑配置
