# All rights reserved.
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.

include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

PKG_NAME:=warp
PKG_BUILD_PARALLEL:=1
PKG_BUILD_DIR:=$(KERNEL_BUILD_DIR)/$(PKG_NAME)

PKG_VERSION:=3_1
PKG_RELEASE:=3
PKG_SOURCE:=
WARP_SRC_DIR:=./src
PATCH_DIR:=./patches

PKG_KCONFIG:= \
	WARP_CONFIG_MODE \
	WARP_VERSION \
	WARP_DBG_SUPPORT \
	WED_HW_RRO_SUPPORT \
	MTK_MEMORY_SHRINK \
	WARP_CHIPSET \
	WARP_WO_EMBEDDED_LOAD \
	WARP_MEMORY_LEAK_DBG \
	TARGET_mediatek

PKG_CONFIG_DEPENDS:=$(patsubst %,CONFIG_%,$(sort $(PKG_KCONFIG)))

include $(INCLUDE_DIR)/package.mk

TAR_CMD=$(HOST_TAR) -C $(1)/.. $(TAR_OPTIONS)

# Validate package source/build boundary before cleanup.
override VENDOR_WIFI_GUARD := $(TOPDIR)/package/mtk/drivers/vendor-wifi-guard.sh
override VENDOR_WIFI_SOURCE_DIR := $(CURDIR)/src

.PHONY: vendor-wifi-predelete-guard
vendor-wifi-predelete-guard:
	@$(VENDOR_WIFI_GUARD) "$(TOPDIR)" "$(VENDOR_WIFI_SOURCE_DIR)" "$(KERNEL_BUILD_DIR)" "$(PKG_BUILD_DIR)" "warp" "$(if $(filter-out undefined,$(origin USE_SOURCE_DIR)),active,)" "$(if $(filter-out undefined,$(origin USE_GIT_TREE)),active,)" "$(if $(filter-out undefined,$(origin USE_GIT_SRC_CHECKOUT)),active,)" "$(BUILD_VARIANT)"

STAMP_PREPARED_DEPENDS += | vendor-wifi-predelete-guard
force-clean-build: vendor-wifi-predelete-guard

define KernelPackage/warp
  CATEGORY:=MTK Properties
  TITLE:=MTK WARP driver (MT7987)
  DEPENDS:=+kmod-mediatek_hnat
  FILES:=$(PKG_BUILD_DIR)/mtk_warp.ko
  AUTOLOAD:=$(call AutoLoad,60,mtk_warp,1)
  SUBMENU:=Drivers
  MENU:=1
  VARIANT:=custom
  DEFAULT_VARIANT:=1
endef

define KernelPackage/warp/config
	source "$(SOURCE)/config.in"
endef

# MT7987 only
WARP_KCONFIG_FLAGS:= \
	CONFIG_WARP_CONFIG_MODE=1 \
	CONFIG_WARP_CHIPSET="mt7987" \
	CONFIG_WARP_VERSION="3_1" \
	CONFIG_WARP_DBG_SUPPORT=y \
	CONFIG_TARGET_mediatek=y

WARP_KERNEL_KCFLAGS = $(call iremap,$(BUILD_DIR),$(notdir $(BUILD_DIR))) $(filter-out -fno-plt,$(call qstrip,$(CONFIG_EXTRA_OPTIMIZATION))) $(call qstrip,$(CONFIG_KERNEL_CFLAGS))

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(CP) $(WARP_SRC_DIR)/* $(PKG_BUILD_DIR)/
	$(Build/Patch)
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include/mtk-warp-custom/mcu
	$(CP) $(PKG_BUILD_DIR)/*.h $(1)/usr/include/mtk-warp-custom/
	$(CP) $(PKG_BUILD_DIR)/mcu/*.h $(1)/usr/include/mtk-warp-custom/mcu/
endef

define Build/Compile
	+$(MAKE) $(PKG_JOBS) -C "$(LINUX_DIR)" V=1 \
		$(KERNEL_MAKE_FLAGS) \
		M="$(PKG_BUILD_DIR)" \
		$(WARP_KCONFIG_FLAGS) \
		KCFLAGS="$(WARP_KERNEL_KCFLAGS)" \
		modules
endef

TARGET_CFLAGS += \
	$(addprefix -D,$(WARP_KCONFIG_FLAGS))

MAKE_FLAGS += \
	$(WARP_KCONFIG_FLAGS)

TARGET_CFLAGS += -DCONFIG_SUPPORT_OPENWRT
MAKE_FLAGS += CONFIG_SUPPORT_OPENWRT=y

# Register only MT7987 package
$(eval $(call KernelPackage,warp))
