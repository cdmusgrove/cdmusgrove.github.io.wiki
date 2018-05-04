Workaround Disable Git SSL verification in the server hosting FishEye/Crucible with the following commands: git config --global http.sslVerify false

Resolution Import the Git server self signed certificate Configure the Git client to refer to the cacerts that have the imported certificate: git config --system http.sslCAPath /path/to/cacerts