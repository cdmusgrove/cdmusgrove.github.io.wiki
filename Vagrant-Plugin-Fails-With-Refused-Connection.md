If installing a vagrant plugin fails because of a failed connection from host failing to respond (i.e. specs.4.8.gz) you may need to configure the vagrant proxy.

First, you will need to fix the "SSL verification error for certificate in certificate chain" error that will occur next:

Add your proxy/firewall's certificate to the list of trusted certificates for the embedded Ruby that Vagrant uses.
  1.  From command line:  certlm.exe
  2.  Right-click the certificate to export and select All Tasks > Export
  3.  Select Base-64 encoded X.509 (.CER) for the file export format
  4.  Edit `C:\Hashicorp\Vagrant\embedded\cacert.pem`
  5.  Append your certificate in pem format

Then setup vagrant proxy:

1. `$env:http_proxy="user:password@host:port"; $env:https_proxy="user:password@host:port"; vagrant plugin install vagrant-proxyconf`
2. `set VAGRANT_HTTP_PROXY="%http_proxy%"`
3. `set VAGRANT_NO_PROXY="127.0.0.1"`
4. `vagrant plugin install <plugin name>`

Sources:
* https://stackoverflow.com/questions/19872591/how-to-use-vagrant-in-a-proxy-environment#comment62866211_21306809
* https://superuser.com/questions/1122599/installing-vagrant-plugin-on-the-corporate-network