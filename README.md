# NET-SNMP

1. $env:PATH += ";C:\net-snmp-win64\bin;C:\net-snmp-win64\sbin"  
2. $env:PATH += ";C:\Users\LENOVO\net-snmp-win64\bin;C:\Users\LENOVO\net-snmp-win64\sbin" 
3. $env:MIBDIRS = "C:\Users\LENOVO\net-snmp-win64\share\snmp\mib"

# To test

snmptranslate -On SNMPv2-MIB::sysUpTime.0 
