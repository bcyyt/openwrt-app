# luci-app-zte-wifi — 中兴 mesh 无线采集守护 + 无线参数下发
# 纯脚本包(无编译): python3 守护 + LuCI 视图 + procd 服务
include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-zte-wifi
PKG_VERSION:=5.3
PKG_RELEASE:=1
PKG_LICENSE:=MIT
PKG_MAINTAINER:=bcyyt

include $(INCLUDE_DIR)/package.mk

define Package/luci-app-zte-wifi
  SECTION:=luci
  CATEGORY:=LuCI
  SUBMENU:=3. Applications
  TITLE:=ZTE Mesh wireless collection and provisioning (zte-wifi)
  DEPENDS:=+python3-light +python3-urllib +python3-socket
  PKGARCH:=all
endef

define Package/luci-app-zte-wifi/description
  zte-wifi 守护通过中兴路由器本地 WebUI 协议登录 mesh 节点采集无线客户端
  (仪表盘徽标 /tmp/zte-wifi.json /www/cgi-bin/zteinfo)。
  v5 新增无线参数下发: SSID/密码/信道/频宽, AES+RSA 与官方前端同款加密,
  默认 dry-run, 实发自动备份并回读验证, 支持一键回滚;
  非路由器 LAN 网段的自动发现节点丢弃; 信道×频宽合法性预校验。
endef

define Build/Compile
endef

define Package/luci-app-zte-wifi/conffiles
/etc/config/zte-wifi
endef

define Package/luci-app-zte-wifi/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(INSTALL_BIN) ./root/usr/lib/zte-wifi.py $(1)/usr/lib/
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./root/etc/init.d/zte-wifi $(1)/etc/init.d/
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) ./root/etc/config/zte-wifi $(1)/etc/config/zte-wifi
	$(INSTALL_DIR) $(1)/usr/share/luci/menu.d
	$(INSTALL_DATA) ./root/usr/share/luci/menu.d/luci-app-zte-wifi.json $(1)/usr/share/luci/menu.d/
	$(INSTALL_DIR) $(1)/usr/share/rpcd/acl.d
	$(INSTALL_DATA) ./root/usr/share/rpcd/acl.d/luci-app-zte-wifi.json $(1)/usr/share/rpcd/acl.d/
	$(INSTALL_DIR) $(1)/www/luci-static/resources/view
	$(INSTALL_DATA) ./root/www/luci-static/resources/view/zte-wifi.js $(1)/www/luci-static/resources/view/
	$(INSTALL_DIR) $(1)/www/cgi-bin
	$(INSTALL_BIN) ./root/www/cgi-bin/zteinfo $(1)/www/cgi-bin/
endef

$(eval $(call BuildPackage,luci-app-zte-wifi))
