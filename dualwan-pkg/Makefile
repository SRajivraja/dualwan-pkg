include $(TOPDIR)/rules.mk

PKG_NAME:=dualwan-setup
PKG_VERSION:=1.0
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0-only

include $(INCLUDE_DIR)/package.mk

define Package/dualwan-setup
  SECTION:=net
  CATEGORY:=Network
  TITLE:=One-command dual-WAN load balancing (mwan3)
  DEPENDS:=+mwan3
  PKGARCH:=all
endef

define Package/dualwan-setup/description
  Helper script that configures a second WAN and an equal-weight
  mwan3 balanced policy. Run: dualwan-setup <port>
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
endef

define Build/Configure
endef

define Build/Compile
endef

define Package/dualwan-setup/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) ./files/dualwan-setup $(1)/usr/bin/dualwan-setup
endef

$(eval $(call BuildPackage,dualwan-setup))
