include $(wildcard $(KERNEL_SRC)/$(DEVICE_MODULES_REL_DIR)/Makefile.include)

EXTRA_SYMBOLS += $(or $(wildcard $(OUT_DIR)/../klee-mediatek-modules/connectivity/conninfra/Module.symvers),$(abspath $(KERNEL_SRC)/../klee-mediatek-modules/connectivity/conninfra/Module.symvers))
EXTRA_SYMBOLS += $(or $(wildcard $(OUT_DIR)/../klee-mediatek-modules/connectivity/connfem/Module.symvers),$(abspath $(KERNEL_SRC)/../klee-mediatek-modules/connectivity/connfem/Module.symvers))

modules modules_install compile_commands.json clean:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) $(KBUILD_OPTIONS) EXTRA_CFLAGS="$(EXTRA_CFLAGS)" KBUILD_EXTRA_SYMBOLS="$(EXTRA_SYMBOLS)" $(@)
