Pressing the power button to hibernate the system; holding the power button down turns off the computer.
```bash
$ sudo vim /etc/systemd/logind.conf.d/neal.conf
[login]
HandlePowerKey=hibernate
HandlePowerKeyLongPress=poweroff
```