When running the packer command to create a virtualbox image, you receive the following error: VT-x is not available (VERR_VMX_NO_VMX)

<br/>

# Cause


<br/>

# Test
* Verify Hyper-V is not running: `sc queryex type= service state= all | find /i "Hyper" | findstr RUNNING`

<br/>

# Workaround
