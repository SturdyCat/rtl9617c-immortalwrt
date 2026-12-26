# SPDX-License-Identifier: GPL-3.0-only
#
# honk: eBPF transparent proxy engine (https://github.com/daeuniverse/honk).
#
# This package ships the official upstream aarch64 musl release binary instead
# of compiling the Rust workspace in-tree:
#
#   - honk's own toolchain is Rust 1.100 plus the nightly pinned in
#     crates/honk-ebpf/rust-toolchain.toml and a pinned bpf-linker. Keeping
#     those out of the firmware build avoids rebuilding a full Rust toolchain
#     for every image.
#   - The upstream `full` artifact embeds the doona dashboard (native-ui) and
#     the Clash API. It is a static aarch64 musl binary, so it needs no libc or
#     libstdc++ from the image.
#
# honk still needs kernel BTF at runtime (/sys/kernel/btf/vmlinux for the
# CO-RE relocations), which is enabled via CONFIG_KERNEL_DEBUG_INFO_BTF in the
# build seed config. The kernel modules below are compiled with the firmware
# because their vermagic must match this exact kernel.
#
# License note: honk itself is GPL-3.0-only. The embedded doona dashboard is
# shipped inside the binary; its notices are part of the upstream archive.
#
# The upstream package (daeuniverse/openwrt-packages) builds honk-core from
# source and depends on vmlinux-btf; this package needs neither. It also must
# not install a libc/libstdcpp dependency: the release binary is fully static.

include $(TOPDIR)/rules.mk

PKG_NAME:=honk
PKG_VERSION:=0.1.0_beta7
PKG_RELEASE:=1

HONK_GIT_TAG:=v0.1.0-beta.7
HONK_ASSET:=honk-core-$(HONK_GIT_TAG)-aarch64-unknown-linux-musl-full.tar.gz
HONK_ASSET_URL:=https://github.com/daeuniverse/honk/releases/download/$(HONK_GIT_TAG)

PKG_SOURCE:=$(HONK_ASSET)
PKG_SOURCE_URL:=$(HONK_ASSET_URL)
PKG_HASH:=27f7ec240766f0147f309dcd46393bb8a20c7661140523a202574d89309e398d

PKG_LICENSE:=GPL-3.0-only
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DIR:=$(BUILD_DIR)/honk-$(PKG_VERSION)

include $(INCLUDE_DIR)/package.mk

define Package/honk
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  TITLE:=eBPF transparent proxy engine (prebuilt honk-core with embedded UI)
  URL:=https://github.com/daeuniverse/honk
  LICENSE:=GPL-3.0-only
  # The aarch64 musl release binary is only valid on the Taurus (RTL9617C) target.
  DEPENDS:=@TARGET_taurus \
	+kmod-veth +kmod-sched-core +kmod-sched-bpf \
	+kmod-nft-core +kmod-nft-queue +kmod-nfnetlink-queue +kmod-nf-conntrack \
	+jsonfilter +v2ray-geoip +v2ray-geosite
endef

define Package/honk/description
 honk is an eBPF transparent proxy engine inspired by dae and sing-box. It
 takes over forwarded traffic with TC eBPF programs, creates the dae0 link pair
 and the daens network namespace, and optionally stages ambiguous LAN UDP flows
 through NFQUEUE. This package contains the official aarch64 musl build with
 the Clash API, the native API and the embedded doona dashboard (served at /ui).
 Kernel BTF is required; it is provided by CONFIG_KERNEL_DEBUG_INFO_BTF.
endef

define Package/honk/conffiles
/etc/config/honk
/etc/honk/config.dae
endef

# The release archive has a single honk-core-<tag>-<target>-full/ top directory
# and no build system, so unpack it straight into PKG_BUILD_DIR.
define Build/Prepare
	rm -rf $(PKG_BUILD_DIR)
	mkdir -p $(PKG_BUILD_DIR)
	$(TAR) -xzf $(DL_DIR)/$(PKG_SOURCE) -C $(PKG_BUILD_DIR) --strip-components=1
	test -x $(PKG_BUILD_DIR)/honk-core
endef

# apk replaces a conffile the user never edited with the packaged one, which has
# no option enabled, so the boot setting is saved here for honk.uci-defaults.
define Package/honk/preinst
#!/bin/sh
[ -z "$${IPKG_INSTROOT}" ] || exit 0
enabled="$$(uci -q get honk.config.enabled)"
[ -z "$$enabled" ] || echo "$$enabled" > /tmp/honk-autostart
exit 0
endef

define Package/honk/postinst
#!/bin/sh
[ -z "$${IPKG_INSTROOT}" ] || exit 0
case "$$(uci -q get honk.config.enabled)" in
1|on|true|yes|enabled) /etc/init.d/honk restart ;;
esac
exit 0
endef

define Build/Compile
endef

define Package/honk/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/honk-core $(1)/usr/bin/honk-core

	$(INSTALL_DIR) $(1)/usr/share/licenses/honk
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/LICENSE $(1)/usr/share/licenses/honk/LICENSE
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/doona/NOTICE $(1)/usr/share/licenses/honk/doona-NOTICE
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/doona/THIRD-PARTY-NOTICES.txt $(1)/usr/share/licenses/honk/doona-THIRD-PARTY-NOTICES.txt
	$(INSTALL_DIR) $(1)/usr/share/licenses/honk/doona-LICENSES
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/doona/LICENSES/* $(1)/usr/share/licenses/honk/doona-LICENSES/

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) $(CURDIR)/files/honk.init $(1)/etc/init.d/honk
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) $(CURDIR)/files/honk.config $(1)/etc/config/honk
	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_BIN) $(CURDIR)/files/honk.uci-defaults $(1)/etc/uci-defaults/90-honk-autostart
	$(INSTALL_DIR) $(1)/etc/honk
	$(INSTALL_CONF) $(CURDIR)/files/config.dae $(1)/etc/honk/config.dae
	$(INSTALL_DIR) $(1)/lib/upgrade/keep.d
	printf '%s\n' '/etc/honk/data/' > $(1)/lib/upgrade/keep.d/honk

	# honk looks in /usr/share/honk before the dae locations.
	$(INSTALL_DIR) $(1)/usr/share/honk
	$(LN) ../v2ray/geoip.dat $(1)/usr/share/honk/geoip.dat
	$(LN) ../v2ray/geosite.dat $(1)/usr/share/honk/geosite.dat
endef

$(eval $(call BuildPackage,honk))
