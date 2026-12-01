# SPDX-License-Identifier: GPL-2.0
ccflags-y += -O1
ccflags-y += -Wno-unused-variable
ccflags-y += -Wno-date-time
ccflags-y += -I$(src)/include
ccflags-y += -I$(src)/platform
ccflags-y += -I$(src)/hal/btc
ccflags-y += -I$(src)/hal/phydm

ccflags-y += -DCONFIG_RTL8188E
ccflags-y += -DCONFIG_MP_INCLUDED
ccflags-y += -DCONFIG_POWER_SAVING
ccflags-y += -DCONFIG_EFUSE_CONFIG_FILE
ccflags-y += -DEFUSE_MAP_PATH=\"/system/etc/wifi/wifi_efuse_8189e.map\"
ccflags-y += -DWIFIMAC_PATH=\"/data/wifimac.txt\"
ccflags-y += -DCONFIG_LOAD_PHY_PARA_FROM_FILE
ccflags-y += -DREALTEK_CONFIG_PATH=\"/lib/firmware/\"
ccflags-y += -DCONFIG_TXPWR_BY_RATE=1
ccflags-y += -DCONFIG_TXPWR_BY_RATE_EN=0
ccflags-y += -DCONFIG_TXPWR_LIMIT=1
ccflags-y += -DCONFIG_TXPWR_LIMIT_EN=0
ccflags-y += -DCONFIG_RTW_ADAPTIVITY_EN=0
ccflags-y += -DCONFIG_RTW_ADAPTIVITY_MODE=0
ccflags-y += -DCONFIG_IEEE80211W
ccflags-y += -DCONFIG_RTW_SDIO_PM_KEEP_POWER
ccflags-y += -DCONFIG_BR_EXT
ccflags-y += -DCONFIG_BR_EXT_BRNAME=\"br0\"
ccflags-y += -DCONFIG_RTW_NETIF_SG
ccflags-y += -DCONFIG_RTW_DEBUG
ccflags-y += -DRTW_LOG_LEVEL=4
ccflags-y += -DCONFIG_PROC_DEBUG
ccflags-y += -DCONFIG_RTW_UP_MAPPING_RULE=0
ccflags-y += -DDM_ODM_SUPPORT_TYPE=0x04
ccflags-y += -DCONFIG_IOCTL_CFG80211
ccflags-y += -DRTW_USE_CFG80211_STA_EVENT
ccflags-y += -DCONFIG_RADIO_WORK

obj-$(CONFIG_S9082C) += s9082c.o

s9082c-y := \
	core/rtw_cmd.o \
	core/rtw_security.o \
	core/rtw_debug.o \
	core/rtw_io.o \
	core/rtw_ioctl_query.o \
	core/rtw_ioctl_set.o \
	core/rtw_ieee80211.o \
	core/rtw_mlme.o \
	core/rtw_mlme_ext.o \
	core/rtw_mi.o \
	core/rtw_wlan_util.o \
	core/rtw_vht.o \
	core/rtw_pwrctrl.o \
	core/rtw_rf.o \
	core/rtw_chplan.o \
	core/rtw_recv.o \
	core/rtw_sta_mgt.o \
	core/rtw_ap.o \
	core/mesh/rtw_mesh.o \
	core/mesh/rtw_mesh_pathtbl.o \
	core/mesh/rtw_mesh_hwmp.o \
	core/rtw_xmit.o \
	core/rtw_p2p.o \
	core/rtw_rson.o \
	core/rtw_tdls.o \
	core/rtw_br_ext.o \
	core/rtw_iol.o \
	core/rtw_sreset.o \
	core/rtw_btcoex_wifionly.o \
	core/rtw_btcoex.o \
	core/rtw_beamforming.o \
	core/rtw_odm.o \
	core/rtw_rm.o \
	core/rtw_rm_fsm.o \
	core/rtw_rm_util.o \
	core/efuse/rtw_efuse.o \
	core/rtw_sdio.o \
	core/rtw_mp.o \
	os_dep/osdep_service.o \
	os_dep/linux/os_intfs.o \
	os_dep/linux/sdio_intf.o \
	os_dep/linux/sdio_ops_linux.o \
	os_dep/linux/ioctl_linux.o \
	os_dep/linux/xmit_linux.o \
	os_dep/linux/mlme_linux.o \
	os_dep/linux/recv_linux.o \
	os_dep/linux/ioctl_cfg80211.o \
	os_dep/linux/rtw_cfgvendor.o \
	os_dep/linux/wifi_regd.o \
	os_dep/linux/rtw_android.o \
	os_dep/linux/rtw_proc.o \
	os_dep/linux/rtw_rhashtable.o \
	os_dep/linux/ioctl_mp.o \
	os_dep/linux/custom_gpio_linux.o \
	hal/hal_intf.o \
	hal/hal_com.o \
	hal/hal_com_phycfg.o \
	hal/hal_phy.o \
	hal/hal_dm.o \
	hal/hal_dm_acs.o \
	hal/hal_btcoex_wifionly.o \
	hal/hal_btcoex.o \
	hal/hal_mp.o \
	hal/hal_mcc.o \
	hal/hal_hci/hal_sdio.o \
	hal/led/hal_led.o \
	hal/led/hal_sdio_led.o \
	hal/HalPwrSeqCmd.o \
	hal/rtl8188e/Hal8188EPwrSeq.o \
	hal/rtl8188e/rtl8188e_xmit.o \
	hal/rtl8188e/rtl8188e_sreset.o \
	hal/rtl8188e/rtl8188e_hal_init.o \
	hal/rtl8188e/rtl8188e_phycfg.o \
	hal/rtl8188e/rtl8188e_rf6052.o \
	hal/rtl8188e/rtl8188e_dm.o \
	hal/rtl8188e/rtl8188e_rxdesc.o \
	hal/rtl8188e/rtl8188e_cmd.o \
	hal/rtl8188e/hal8188e_s_fw.o \
	hal/rtl8188e/hal8188e_t_fw.o \
	hal/rtl8188e/hal8188e_s9082c_fw.o \
	hal/rtl8188e/hal8188e_s9082c_tables.o \
	hal/rtl8188e/sdio/sdio_halinit.o \
	hal/rtl8188e/sdio/rtl8189es_led.o \
	hal/rtl8188e/sdio/rtl8189es_xmit.o \
	hal/rtl8188e/sdio/rtl8189es_recv.o \
	hal/rtl8188e/sdio/sdio_ops.o \
	hal/efuse/rtl8188e/HalEfuseMask8188E_SDIO.o \
	hal/phydm/phydm_debug.o \
	hal/phydm/phydm_antdiv.o \
	hal/phydm/phydm_soml.o \
	hal/phydm/phydm_smt_ant.o \
	hal/phydm/phydm_antdect.o \
	hal/phydm/phydm_interface.o \
	hal/phydm/phydm_phystatus.o \
	hal/phydm/phydm_hwconfig.o \
	hal/phydm/phydm.o \
	hal/phydm/phydm_dig.o \
	hal/phydm/phydm_pathdiv.o \
	hal/phydm/phydm_rainfo.o \
	hal/phydm/phydm_dynamictxpower.o \
	hal/phydm/phydm_adaptivity.o \
	hal/phydm/phydm_cfotracking.o \
	hal/phydm/phydm_noisemonitor.o \
	hal/phydm/phydm_beamforming.o \
	hal/phydm/phydm_direct_bf.o \
	hal/phydm/phydm_dfs.o \
	hal/phydm/txbf/halcomtxbf.o \
	hal/phydm/txbf/haltxbfinterface.o \
	hal/phydm/txbf/phydm_hal_txbf_api.o \
	hal/phydm/phydm_adc_sampling.o \
	hal/phydm/phydm_ccx.o \
	hal/phydm/phydm_psd.o \
	hal/phydm/phydm_primary_cca.o \
	hal/phydm/phydm_cck_pd.o \
	hal/phydm/phydm_rssi_monitor.o \
	hal/phydm/phydm_auto_dbg.o \
	hal/phydm/phydm_math_lib.o \
	hal/phydm/phydm_api.o \
	hal/phydm/phydm_pow_train.o \
	hal/phydm/phydm_lna_sat.o \
	hal/phydm/phydm_pmac_tx_setting.o \
	hal/phydm/phydm_mp.o \
	hal/phydm/phydm_cck_rx_pathdiv.o \
	hal/phydm/halrf/halrf.o \
	hal/phydm/halrf/halrf_debug.o \
	hal/phydm/halrf/halphyrf_ce.o \
	hal/phydm/halrf/halrf_powertracking_ce.o \
	hal/phydm/halrf/halrf_powertracking.o \
	hal/phydm/halrf/halrf_kfree.o \
	hal/phydm/halrf/halrf_psd.o \
	hal/phydm/rtl8188e/halhwimg8188e_mac.o \
	hal/phydm/rtl8188e/halhwimg8188e_bb.o \
	hal/phydm/rtl8188e/halhwimg8188e_rf.o \
	hal/phydm/halrf/rtl8188e/halrf_8188e_ce.o \
	hal/phydm/rtl8188e/phydm_regconfig8188e.o \
	hal/phydm/rtl8188e/hal8188erateadaptive.o \
	hal/phydm/rtl8188e/phydm_rtl8188e.o \
	platform/platform_ops.o
