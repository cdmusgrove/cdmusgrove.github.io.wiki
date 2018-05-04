When running the packer command to create a virtualbox image, you receive the following error: VT-x is not available (VERR_VMX_NO_VMX)

<br/>

# Cause(s)
* Virtualized HV is disabled for the outer guest which will prevent any guest hypervisor that requires hardware-assisted virtualization to run.
* Hyper-V is enabled and running

<br/>

# Test(s)
* Verify Hyper-V is not running: `sc queryex type= service state= all | find /i "Hyper" | findstr RUNNING`

<br/>

# Possible Solution(s)
* If Hyper-V is enabled, disable using this command: `dism.exe /Online /Disable-Feature:Microsoft-Hyper-V`
* Read [Running Nested VMs](https://communities.vmware.com/docs/DOC-8970)
* To enable virtualized HV, select VM->Settings and navigate to the processor settings screen. Check the box next to  "Virtualize Intel VT-x/EPT or AMD-V/RVI."
