## IEEE 802.11 Protocol Usage
Below is examples of the minimum requirements for selecting a 802.11 protocol (--hw-mode/-H). However, some additional arguments may also be supported by the toolkit to allow for fine-tuning.

### 802.11b
```
python rogue.py -I wlan0 -H b -C 1 --auth open --internet
```

### 802.11g
```
python rogue.py -I wlan0 -H g -C 1 --auth open --internet
```

### 802.11a
```
python rogue.py -I wlan0 -H a -C 36 --auth open --internet
```

```
#	freq		HT40-		HT40+
#	2.4 GHz		5-13		1-7 (1-9 in Europe/Japan)
#	5 GHz		40,48,56,64	36,44,52,60
```

### 802.11n (2.4 GHz)
```
python rogue.py -I wlan0 -H n -C 1 --auth open --internet
```

### 802.11n (5 GHz)
```
python rogue.py -I wlan0 -H n --freq 5 -C 36 --auth open --internet
```

```
#	freq		HT40-		HT40+
#	2.4 GHz		5-13		1-7 (1-9 in Europe/Japan)
#	5 GHz		40,48,56,64	36,44,52,60
```

### 802.11ac
```
python rogue.py -I wlan0 -H ac -C 36 --auth open --internet --ht-mode 2 --require-ht --wmm-enabled --disable-short20 --disable-short40
```

```
#	freq		HT40-		HT40+
#	2.4 GHz		5-13		1-7 (1-9 in Europe/Japan)
#	5 GHz		40,48,56,64	36,44,52,60
```

## Authentication Mode Usage
Below is examples of the minimum requirements for selecting a authentication method. However, some additional arguments may also be supported by the toolkit for each method to allow for fine-tuning.

### OPEN
```
python rogue.py -I wlan0 -H g -C 6 --auth open --internet
```

### WEP
```
python rogue.py -I wlan0 -H g -C 6 --auth wep --wep-key-version 0 --wep-key 4141414141 --internet
```

### WPA1-PSK
```
python rogue.py -I wlan0 -H g -C 6 --auth wpa-personal --wpa 1 --wpa-passphrase "test test" --internet
```

### WPA2-PSK
```
python rogue.py -I wlan0 -H g -C 6 --auth wpa-personal --wpa 2 --wpa-passphrase "test test" --internet
```

### WPA2-Enterprise
```
python rogue.py --cert-wizard
python rogue.py -I wlan0 -H n -C 6 --auth wpa-enterprise --wpa 2 --ieee8021x 1 --internet
```

*Note: Captured credentials will be stored in `/var/log/freeradius-server-wpe.log`*