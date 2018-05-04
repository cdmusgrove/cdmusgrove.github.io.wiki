When running the packer command to create a virtualbox image, you receive the following error: VT-x is not available (VERR_VMX_NO_VMX)

<br/>

# Cause
The Virtualization option is not enabled for the CPU in the local machine's BIOS and this is required since Hipchat Server guest OS (Ubuntu) is 64-bit.

<br/>

# Workaround
Enable the Virtualization option in the local machine BIOS and restart the computer.
If the BIOS does not have a Virtualization option or it is already enabled, please see this virtualbox forum post for additional workarounds.