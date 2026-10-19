ifeq ($(CONFIG_ARCH_SA510M),y)
dtbo-y += ./ipa/sa510m-ipa.dtbo
dtbo-y += ./eth/sa510m-eth.dtbo
endif

ifeq ($(CONFIG_ARCH_KERA),y)
dtbo-y += ./ipa/kera-ipa.dtbo
endif

ifeq ($(CONFIG_ARCH_SUN),y)
dtbo-y += ./ipa/sun-ipa.dtbo
endif

always-y	:= $(dtb-y) $(dtbo-y)
subdir-y	:= $(dts-dirs)
clean-files	:= *.dtb *.dtbo
