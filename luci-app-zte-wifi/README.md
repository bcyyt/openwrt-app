# luci-app-zte-wifi

中兴 mesh（巡天/问天/晴天系，ZXSLC WebUI 协议）无线采集 + 无线参数下发。

- 守护 `/usr/lib/zte-wifi.py`：登录各节点采集无线客户端（仪表盘徽章），
  mesh 拓扑反哺节点表，非 LAN 网段自动发现节点丢弃
- v5 下发（LuCI「系统 → ZTE Mesh 无线」）：SSID/密码/信道/频宽，
  2.4G/5G 独立，信道下拉按频宽联动过滤（节点信道表），
  子节点仅限信道/频宽，主节点 SSID/密码全网自动同步
- 默认 dry-run；实发自动备份 `/tmp/zte-wifi-backup-*.json` 并回读验证，一键回滚
- 密码 AES-256+RSA 与官方前端同款加密；仅用官方 JS 出现过的写端点

依赖：python3-light / python3-urllib / python3-socket（包 DEPENDS 自动拉）

- v5.4: 自动备份最多保留最近 5 个（新建备份与列表时自动清理）
