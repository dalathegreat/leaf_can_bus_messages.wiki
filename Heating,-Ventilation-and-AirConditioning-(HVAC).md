### HeaterTemp
Type: Integer
Description: Heater temperature from 16.5°C to 30°C set by the driver. Apparently this value increases/decreases accordingly to the heater’s UP/DOWN button, but the values interval sometimes shifts. Further analysis are required to check how to convert the HEX values to the range 16.5-30.

Query: 
```
0x744 02 21 10 00 00 00 00 00
```

Answer:
```
0x764 10 36 61 10 30 3b 33 0d
0x764 21 2f 3b 00 32 0e 00 80
0x764 22 84 >8D< 00 00 00 00 00
```
Formula: HeaterTemp = data[2];

### FanSpeed
Type: Integer
Description: Fan speed from 0 (off) to 8 (max)

Query: 
```
0x744 02 21 10 00 00 00 00 00
```

Answer:
```
0x764 10 36 61 10 30 3b 33 0d
0x764 21 2f 3b 00 32 0e 00 80
0x764 22 >84< 8D 00 00 00 00 00
```
Formula: FanSpeed = data[1] - 131 ;