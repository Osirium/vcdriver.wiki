## Virtual machine management: SFTP

SFTP can be used to transfer files between the client and the virtual
machine using the `download` and `upload` methods, which rely on 
[Fabric](http://www.fabfile.org/)'s `get` and `put` respectively.
These methods needs the two SSH configuration values you can find in 
the `[Virtual Machine Remote Management]` section of the configuration 
(See [[Example 1|Example-1]]).

You can also use the `sudo` mode.

```python
>>> from vcdriver.vm import VirtualMachine
>>> from vcdriver.config import load
>>> load('path/to/vcdriver.ini')
>>> vm = VirtualMachine(name='vm_name', template='vm_template')
>>> vm.create()
Vcenter session opened with ID 52d75977-360d-0923-39ff-b914fd323d61
Waiting for [Create virtual machine "vm_name" from template "vm_template"] ... 0:00:10.074632
>>> vm.upload(remote_path='remote/path', local_path='local/path', use_sudo=True)
Waiting for [Get IP] ... 0:01:03.292489
[admin@10.0.0.1] put: local/path -> remote/path
>>> vm.download(remote_path='remote/path', local_path='local/path', use_sudo=True)
[admin@10.0.0.1] download: local/path <- remote/path
```