***
# VM_Task/install_vm.sh 🌜 
<p align="center">
  <img width="380" height="250" src="https://github.com/mhesfahani97/DigiNext-DevOps-BootCamp/assets/110684930/d434b9bd-c4d4-4d65-9c15-cba1d05e1392">
</p>

***
This script automates the setup of virtual machines and networks using various commands. Let's break down the script step by step:

### Network Setup

1. **Define Networks**: The script defines network configurations from XML files for each network name in the `nts` array. This command reads the XML configuration and defines the network.
   
    ```bash
    for nt_name in "${nts[@]}"; do
        virsh net-define ./networks/"$nt_name".xml
    done
    ```

2. **Start Networks**: After defining the networks, they are started using the `virsh net-start` command.

    ```bash
    for nt_name in "${nts[@]}"; do
        virsh net-start "$nt_name"
    done
    ```

3. **Enable Auto-Start**: The networks are configured to start automatically on host boot using the `virsh net-autostart` command.

    ```bash
    for nt_name in "${nts[@]}"; do
        virsh net-autostart "$nt_name"
    done
    ```

### Virtual Machine Disk Creation

1. **Create VM Disks**: The script creates qcow2 disk images for each VM defined in the `vms` array. The disk images are created with a size of 10GB.

    ```bash
    for vm_name in "${vms[@]}"; do
        qemu-img create -f qcow2 ./vm_disks/"$vm_name".qcow2 10G
    done
    ```

### Virtual Machine Installation

1. **Install VMs**: The script iterates through the VM names and installs each VM using the `virt-install` command. A separate terminal is opened for each installation. Memory, CPUs, disk, network, and other settings are configured.

    ```bash
    for vm_name in "${vms[@]}"; do
        if [ "${vms[-1]}" != "${vm_name}" ]; then
            gnome-terminal -- bash -c "virt-install \
                --name "$vm_name" \
                --memory 2048 \
                --vcpus 1 \
                --disk path=./vm_disks/"$vm_name".qcow2,format=qcow2 \
                --network network=nt1,model=virtio \
                --graphics none \
                --console pty,target_type=serial \
                --location ~/soft_ware_work_skill/ubuntu/* \
                --extra-args='console=ttyS0,115200n8 serial'"
            
            read -p "If you have installed $vm_name, press 'y' to start the next installation, or any other key to skip : " answer
            virsh dominfo "$vm_name"
            
            if [ "$answer" != "y" ]; then
                echo "skipping the next installation ... "
                break
            fi
        else
            # Installation process for last VM with two network interfaces
        fi
    done
    ```

### Post-Installation Steps

1. **List Virtual Machines**: After all installations, the script lists all virtual machines, whether running or not, using the `virsh list --all` command.

    ```bash
    virsh list --all
    ```

2. **Display Network Interfaces**: The script displays network interfaces of each virtual machine using the `virsh domiflist` command.

    ```bash
    for vm_name in "${vms[@]}"; do
        echo "$vm_name :"
        virsh domiflist "$vm_name"
    done
    ```

---

**Note**: Ensure the existence of XML files in the `./networks/` directory and the Ubuntu installation ISO in the specified location.
