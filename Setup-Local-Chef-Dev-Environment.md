## Software
* Chef Development Kit 
	* Version:  Windows 2016 x64 2.5.3.1 
	* Link:  https://packages.chef.io/files/stable/chefdk/2.5.3/windows/2016/chefdk-2.5.3-1-x64.msi
* VirtualBox 
	* Version:  5.2 
	* Link:  https://download.virtualbox.org/virtualbox/5.2.10/VirtualBox-5.2.10-122088-Win.exe
* Vagrant 
	* Version:  2.0.3 
	* Link:  https://releases.hashicorp.com/vagrant/2.0.3/vagrant_2.0.3_x86_64.msi
* Powershell 
	* Version:  5.0
	* Link:  https://docs.microsoft.com/en-us/powershell/scripting/setup/installing-windows-powershell?view=powershell-6
* Packer 
	* Version:  1.2.2 
	* Link:  https://releases.hashicorp.com/packer/1.2.2/packer_1.2.2_windows_amd64.zip
        * Unzip to c:\packer\
* Packer Template
	* Link:  https://github.com/mwrock/packer-templates/archive/master.zip
        * Unzip to c:\packer\
* Vagrant-WinRM (plugin)
	* Version:  0.7.0 
	* Link:  https://rubygems.org/gems/vagrant-winrm/versions/0.7.0
* VS Code 
	* Version:  1.2.2 
	* Link:  https://go.microsoft.com/fwlink/?Linkid=852157
* Microsoft Visual C++ 2010 SP1 Redistributable Package (for vagrant to succeed)
	* Version:  2010 SP1
	* Link:  https://download.microsoft.com/download/C/6/D/C6D0FD4E-9E53-4897-9B91-836EBA2AACD3/vcredist_x86.exe
* Windows 10 SSH

<br/>	

## Steps
1.  `packer build -force -only virtualbox-iso vbox-2012r2.json`
  * If packer fails to download the Windows Server 2012 image, the URL is [http://care.dlservice.microsoft.com/dl/download/6/2/A/62A76ABB-9990-4EFC-A4FE-C7D698DAEB96/9600.17050.WINBLUE_REFRESH.140317-1640_X64FRE_SERVER_EVAL_EN-US-IR3_SSS_X64FREE_EN-US_DV9.ISO](http://care.dlservice.microsoft.com/dl/download/6/2/A/62A76ABB-9990-4EFC-A4FE-C7D698DAEB96/9600.17050.WINBLUE_REFRESH.140317-1640_X64FRE_SERVER_EVAL_EN-US-IR3_SSS_X64FREE_EN-US_DV9.ISO)
2.  `vagrant box add windows-2012r2 windows2012r2min-virtualbox.box`
3.  `vagrant plugin install vagrant-winrm`
4.  Write Code
5.  `kitchen create`
6.  `kitchen converge`
7.  Verify, test, update, code and repeat 
8.  `kitchen destroy`

<br/>	

## Note
 * Windows will require CPU Virtualization
 * Windows will Require Hyper-V to be disabled in order to run Virtualbox [(Disable Hyper-V)](http://rizwanansari.net/run-hyper-v-and-virtualbox-on-the-same-machine/)
 * If packer and vagrant PATHS are not correct in windows, use full path to exe i.e. c:\packer\packer.exe
 * [SSL Self Signed Certificate Issue](https://github.nfcu.net/a0475/PersonalTracking/wiki/Unable-to-clone-github-repository-because-of-self-signed-certificate)
 * Steps Source:  [Set up your workstation](https://learn.chef.io/modules/local-development/windows/virtualbox/get-set-up#/)