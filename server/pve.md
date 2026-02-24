# pve
## 1.装机前先设置BIOS 不同的CPU不同的主板设置不同 
### 第二步：核心虚拟化功能开启
这是所有虚拟化平台的基础，必须开启。
| 设置项 | 推荐配置 | 查找路径与说明 |
| :--- | :--- | :--- |
| **SVM Mode** | `Enabled` | SVM (Secure Virtual Machine) 是AMD的硬件虚拟化技术。通常位于 `Advanced` -> `CPU Configuration` 或 `Advanced Frequency Settings` 中。 |
| **IOMMU** | `Enabled` | IOMMU是AMD-Vi技术，是PCI(e)设备直通（如直通显卡、网卡给虚拟机）的**必要条件**。这是AMD平台最关键的一项设置。通常位于 `Advanced` -> `IOMMU` 或 `Chipset` 中。有些技嘉主板可能在 `Peripherals` 选项中。 |

### 第三步：启动模式与兼容性设置
这部分设置关系到PVE能否正常启动以及后续设备直通的成败。
| 设置项 | 推荐配置 | 查找路径与说明 |
| :--- | :--- | :--- |
| **CSM (Compatibility Support Module)** | `Disabled` | **建议禁用CSM**，使系统以纯UEFI模式启动。这是现代操作系统和PVE推荐的模式，可以支持2TB以上的硬盘启动，并为后续使用UEFI方式的虚拟机（如OVMF）打好基础。通常在 `BIOS` 或 `Boot` 选项卡中。 |
| **Secure Boot** | `Disabled` | **建议禁用安全启动**。虽然较新版本的PVE和Debian已开始支持，但在配置硬件直通等高级功能时，安全启动可能会造成不必要的障碍。通常在 `BIOS` 或 `Boot` 选项卡中。 |
| **Fast Boot** | `Disabled` | **建议禁用快速启动**。禁用后，系统在自检时会枚举所有硬件，有助于避免某些PCIe设备在启动阶段因初始化过快或过慢而无法被识别。通常在 `BIOS` 选项卡中。 |

### 第四步：PCIe/直通相关优化
如果你想利用PVE进行显卡直通等操作，以下设置至关重要。如果你只是运行普通虚拟机，这些项可以保持默认。
| 设置项 | 推荐配置 | 查找路径与说明 |
| :--- | :--- | :--- |
| **Above 4G Decoding** (或 `Above 4G MMIO BIOS Assignment`) | `Enabled` | **必须开启**。这个选项允许CPU访问4GB以上的内存地址空间，对于需要大容量显存（如NVIDIA RTX系列）的显卡直通是必须的。通常位于 `Peripherals` 或 `PCI Subsystem Settings` 中。 |
| **Resizable BAR** (或 `Smart Access Memory`) | `Disabled` | **建议禁用**。这个技术主要用于提升AMD显卡在Windows下的游戏性能，但在PVE直通场景下，可能会导致直通后的显卡出现“代码43”等兼容性问题。通常位于 `Peripherals` 或 `PCI Subsystem Settings` 中。 |
| **Primary Graphics Adapter / Init Display First** | 取决于需求 | 如果你计划**直通唯一的独显**给虚拟机，宿主机又需要画面，**必须将首选显卡设置为板载输出**（如果有的话），否则PVE可能会黑屏。如果使用服务器，通常通过IPMI管理，此选项影响不大。 |

### 第五步：保存配置并验证
1.  仔细核对所有设置无误后，按 `F10` 键，选择 `Save & Exit` 保存并重启。
2.  重启进入PVE系统后，打开 **Shell**，执行以下命令来验证关键功能是否已成功开启：
    ```bash
    dmesg | grep -e IOMMU -e AMD-Vi
    ```
    你应该能看到类似 `AMD-Vi: IOMMU enabled` 或 `IOMMU enabled` 的输出信息。

    ```bash
    dmesg | grep -e "4G above"
    ```
    这条命令用于验证 `Above 4G Decoding` 是否生效。

3.  进一步验证IOMMU分组是否正常，可以执行：
    ```bash
    find /sys/kernel/iommu_groups/ -type l
    ```
    如果该命令列出了很多设备，说明IOMMU功能工作正常。
# lspci -vv | grep -E "Region.*(64-bit)|Memory at" 反馈给ai看`Above 4G`结果

## 2.优化脚本 根据pve系统版本 https://github.com/Mapleawaa/PVE-Tools-9 
如果换源失败可以用下列命令
```
cp /usr/share/perl5/PVE/APLInfo.pm /usr/share/perl5/PVE/APLInfo.pm.bak
```
```
sed -i 's|http://download.proxmox.com|https://mirrors.ustc.edu.cn/proxmox|g' /usr/share/perl5/PVE/APLInfo.pm
```
```
systemctl restart pvedaemon
```
