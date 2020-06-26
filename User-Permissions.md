
The application requires access to the network device. This normally requires elevated privileges. The quickest way to provide these privileges is to run the application as root or administrator. If executed in this manner this application will lower privileges after obtaining access to the network interface. However, a safer route is to provide the application or your user with the required permissions as described in this document.

**Index**
- [Linux](#linux)
- [OSX](#osx)
- [Windows](#windows)

## Linux

To run _electronjs_ application with elevated privileges:
```
sudo setcap cap_net_raw,cap_net_admin=eip \
  `pwd`/monsterinthemiddle-{VERSION}-linux-x64/monsterinthemiddle
echo "`pwd`/monsterinthemiddle-{VERSION}-linux-x64/' \ 
  | sudo tee /etc/ld.so.conf.d/monsterinthemiddle.conf
sudo ldconfig
```

Use `setcap` to change application privileges. For nodejs without electron it is enough to change the permissions on the global nodejs binary. When testing electron from the non-packaged repository the `node_modules/electron/dist/electron` should be used with setcap and the directory where libffmpeg.so is found used for ld.so.conf.

Further details: setcap elevates permissions of the binary but restricts the ways in which additional library code can be loaded. As a result LD_LIBRARY_PATH does not work as expected and electronjs is unable to find certain libraries it needs. To resolve this we can add the library path to the system ld.so config. To revert permissions use `setcap -r <binary_file>`. (Additional discussion: https://github.com/atom/electron/issues/4583)

## OSX

You can change the permissions on the network device and then run the app (double click) as your own user:

```
sudo chgrp staff /dev/bpf*
sudo chmod g+rw /dev/bpf*
```

After each system reboot OSX will revert the permissions back to the original so this modification must be made before executing Monster in the Middle. To make the permission change permanent across system reboot run the following commands to create startup items in ``/Library/StartupItems/``:

```
sudo su

mkdir /Library/StartupItems/ChmodBPF

cat <<EOF > /Library/StartupItems/ChmodBPF/ChmodBPF
#! /bin/sh
. /etc/rc.common
StartService () {
chgrp staff /dev/bpf*
chmod g+rw /dev/bpf*
}
StopService () { return 0; }
RestartService () { StartService; }
RunService "$1"
EOF

cat <<EOF > /Library/StartupItems/ChmodBPF/ChmodBPF.sh
#!/bin/bash
syslog -s -l notice "ChmodBPF: Setting permissions for /dev/bpf*"
/usr/bin/chgrp staff /dev/bpf*
/bin/chmod g+rw /dev/bpf*
EOF

cat <<EOF > /Library/StartupItems/ChmodBPF/StartupParameters.plist
{
	Description     = "Change BPF permissions";
	Provides        = ("ChmodBPF");
}
EOF
```

## Windows

On windows with Winpcap/Npcap or Wireshark installed the default is to allow all users to access the network monitoring capabilities. If NPcap is installed (comes as part of most recent wireshark installation or can be downloaded and installed seperately) and is configured during installation to restrict access to administrator users only you need to execute this application as Administrator or reinstall Npcap and change the configuration to allow all users to access network monitoring.

To run application with administrator privileges: 
```
powershell.exe Start-Process -FilePath <executable> WindowStyle hidden -Verb runAs
```
