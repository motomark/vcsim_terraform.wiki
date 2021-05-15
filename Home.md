# VCSIM and Terraform Notes

## VCSIM VMWare Features:
https://github.com/vmware/govmomi/wiki/vcsim-features

Terraform VSphere Provider:
https://registry.terraform.io/providers/hashicorp/vsphere/latest/docs

govc command summary:
https://fabianlee.org/2019/03/09/vmware-using-the-govc-cli-to-automate-vcenter-commands/

govc commands:
https://www.unixarena.com/2019/06/govmomi-installing-and-configuring-govc-cli-for-vsphere.html/

## GOVC and VCSIM Installation on the Pi

	1. Download VCSIM for ARM6(Pi) d: 
	 HYPERLINK "https://github.com/vmware/govmomi/releases/download/v0.25.0/vcsim_Linux_armv6.tar.gz"https://github.com/vmware/govmomi/releases/download/v0.25.0/vcsim_Linux_armv6.tar.gz
	
	2. Download GOVC for ARM6 (Pi)
	 HYPERLINK "https://github.com/vmware/govmomi/releases/download/v0.25.0/govc_Windows_armv6.zip"https://github.com/vmware/govmomi/releases/download/v0.25.0/govc_Windows_armv6.zip
	
	3. dzip –d and tar –xvf both and moved bins to new  ~/vcsim and ~/govc dirs.
	
	4. Ran up vcsim
	~/vcsim/vcsim to discover the GOVC_URL env variable:
	export GOVC_URL=https://user:pass@127.0.0.1:8989/sdk
	
	
	5. For ease of use  added the following exports to ~/.profile and put vcsim and govc on my PATH
	export GOVC_URL=https://user:pass@127.0.0.1:8989/sdk
	export GOVC_INSECURE=true
	export PATH=/home/pi/govc:$PATH
	export PATH=/home/pi/vcsim:$PATH
	
	6. Now run up 'vcsim' as a background proc: in the shell
	vcsim & (make a note of the PID)
	
	7. Now in the same shell try govc list – see here:

## GOVC and VCSIM on Windows:

	1. Download the latest builds from : https://github.com/vmware/govmomi/releases
	2. Extract to a dir and add to the Windows PATH
	3. Set System ENV variables : 
	GOVC_URL=https://user:pass@127.0.0.1:8989/sdk
	GOVC_INSECURE=true

## Example 'govc'

	$ govc vm.info DC0*
	
	..
	..
	Name:           DC0_C0_RP0_VM0
	  Path:         /DC0/vm/DC0_C0_RP0_VM0
	  UUID:         cd0681bf-2f18-5c00-9b9b-8197c0095348
	  Guest name:   otherGuest
	  Memory:       32MB
	  CPU:          1 vCPU(s)
	  Power state:  poweredOn
	  Boot time:    2021-04-30 15:14:56.131379004 +0100 BST
	  IP address:   
	  Host:         DC0_C0_H1
	Name:           DC0_C0_RP0_VM1
	  Path:         /DC0/vm/DC0_C0_RP0_VM1
	  UUID:         f7c371d6-2003-5a48-9859-3bc9a8b08908
	  Guest name:   otherGuest
	  Memory:       32MB
	  CPU:          1 vCPU(s)
	  Power state:  poweredOn
	  Boot time:    2021-04-30 15:14:56.173336739 +0100 BST
	  IP address:   
	  Host:         DC0_C0_H0
	
	govc vm.power -off=true -vm.uuid="f7c371d6-2003-5a48-9859-3bc9a8b08908"
	Powering off VirtualMachine:vm-66... OK
	
	govc vm.info DC0*
	
	…
	...
	Name:           DC0_C0_RP0_VM1
	  Path:         /DC0/vm/DC0_C0_RP0_VM1
	  UUID:         f7c371d6-2003-5a48-9859-3bc9a8b08908
	  Guest name:   otherGuest
	  Memory:       32MB
	  CPU:          1 vCPU(s)
	  Power state:  poweredOff
	  Boot time:    <nil>
	  IP address:   
	  Host:         DC0_C0_H0
	

	govc vm.power -on=true -vm.uuid="f7c371d6-2003-5a48-9859-3bc9a8b08908"
	Powering on VirtualMachine:vm-66... OK

	govc vm.info DC0*
	…
	...
	Name:           DC0_C0_RP0_VM1
	  Path:         /DC0/vm/DC0_C0_RP0_VM1
	  UUID:         f7c371d6-2003-5a48-9859-3bc9a8b08908
	  Guest name:   otherGuest
	  Memory:       32MB
	  CPU:          1 vCPU(s)
	  Power state:  poweredOn
	  Boot time:    2021-04-30 16:50:07.493072309 +0100 BST
	  IP address:   
	  Host:         DC0_C0_H0
