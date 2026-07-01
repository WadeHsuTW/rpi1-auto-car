obj-m += hello.o

ARCH ?= arm
CROSS_COMPILE ?= arm-linux-gnueabihf-
# 修正為最新的並排路徑
KDIR ?= /home/wade/Desktop/work/wade_github/rpi_kernel_source

all:
	make ARCH=$(ARCH) CROSS_COMPILE=$(CROSS_COMPILE) -C $(KDIR) M=$(PWD) modules

clean:
	make ARCH=$(ARCH) CROSS_COMPILE=$(CROSS_COMPILE) -C $(KDIR) M=$(PWD) clean
