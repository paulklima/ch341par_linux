MOK_PRIV := /var/lib/shim-signed/mok/MOK.priv
MOK_DER := /var/lib/shim-signed/mok/MOK.der

ifeq ($(KERNELRELEASE), )
KERNELDIR := /lib/modules/$(shell uname -r)/build
PWD :=$(shell pwd)
default:
	$(MAKE) -C $(KERNELDIR)  M=$(PWD)  
clean:
	rm -rf *.mk .tmp_versions Module.symvers *.mod.c *.o *.ko .*.cmd Module.markers modules.order *.a *.mod
load:
	insmod ch34x_pis.ko
unload:
	rmmod ch34x_pis
sign:
	$(KERNELDIR)/scripts/sign-file sha512 $(MOK_PRIV) $(MOK_DER) ch34x_pis.ko
install: default
	@if mokutil --sb-state | grep -q "SecureBoot enabled"; then \
		echo "Secure Boot is enabled, signing module..."; \
		$(MAKE) sign; \
	fi
    
	insmod ch34x_pis.ko || true
	@echo "Installing module..."
	mkdir -p /lib/modules/$(shell uname -r)/kernel/drivers/usb/misc || true
	cp -f ./ch34x_pis.ko /lib/modules/$(shell uname -r)/kernel/drivers/usb/misc/ || true
	depmod -a
uninstall:
	rm -rf /lib/modules/$(shell uname -r)/kernel/drivers/usb/misc/ch34x_pis.ko || true
	depmod -a
else
	obj-m := ch34x_pis.o
endif