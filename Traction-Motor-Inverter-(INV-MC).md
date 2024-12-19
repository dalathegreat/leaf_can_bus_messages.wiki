## Traction Motor Inverter (INV MC)


### Torque (Nm) Information
- **Name**: Torque (Nm)  
- **Type**: Integer  
- **Description**:  
  Motor Torque. Torque is a twisting force that speaks to the engine’s rotational force and measures how much of that twisting force is available when an engine exerts itself. The minimum unit step is `0.25 Nm`.  
- **Query**:  
  `0x784 03 22 12 25 00 00 00 00`  
- **Answer**:  
  `0x78C 05 62 12 25 00 00 FF FF`  
- **Formula**:  
```
Torque = ( data[4] << 8 ) | data[5];
if (Torque & 32768 == 32768):
Torque = Torque | -65536;
Torque = Torque / 64.0
```
### Motor Temp (°C) Information
- **Name**: Motor Temp (°C)  
- **Type**: Integer  
- **Description**:  
  This field is the drive motor temperature.  
- **Query**:  
  `0x784 03 22 11 21 00 00 00 00`  
- **Answer**:  
  `0x78C 04 62 11 21 45 FF FF FF`  
- **Formula**:  
  `Motor Temp = data[4] - 40`