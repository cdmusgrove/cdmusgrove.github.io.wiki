If installing a vagrant plugin fails because of a failed connection from host failing to respond (i.e. specs.4.8.gz) you may need to configure the vagrant proxy.

1. `$env:http_proxy="user:password@host:port"; $env:https_proxy="user:password@host:port"; vagrant plugin install vagrant-proxyconf`
2. `set VAGRANT_HTTP_PROXY="%http_proxy%"`
3. `set VAGRANT_NO_PROXY="127.0.0.1"`
4. `vagrant plugin install <plugin name>`