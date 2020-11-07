* Booting with GRUB on UFS works great.
* Problem usually lies in kernel/device tree.
* QCOM ACPI is not supported or properly recognised by Linux. You'll need 'acpi=off' in cmdline.
* To start with, you'll need a patch like this one: `https://patchwork.kernel.org/project/linux-arm-msm/list/?series=366955`