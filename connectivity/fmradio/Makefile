# SPDX-License-Identifier: GPL-2.0
# Copyright (c) 2021 Mediatek Inc.
#
include $(wildcard $(KERNEL_SRC)/$(DEVICE_MODULES_REL_DIR)/Makefile.include)

EXTRA_SYMBOLS += $(wildcard $(OUT_DIR)/../klee-mediatek-modules/connectivity/common/Module.symvers)
EXTRA_SYMBOLS += $(or $(wildcard $(OUT_DIR)/../klee-mediatek-modules/connectivity/conninfra/Module.symvers),$(abspath $(KERNEL_SRC)/../klee-mediatek-modules/connectivity/conninfra/Module.symvers))

modules modules_install clean:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) $(KBUILD_OPTIONS) KBUILD_EXTRA_SYMBOLS="$(EXTRA_SYMBOLS)" $(@)
