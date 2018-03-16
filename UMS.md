**PowerShell script to setup the Windows firewall on UMS-Server**

```
New-NetFirewallRule -Name "IGEL-UMS-In-TCP" -DisplayName "IGEL UMS TCP" -Direction Inbound -LocalPort 8443,9080,30001,30002 
 -Protocol TCP -Action Allow -Group "IGEL Universal Management Suite"
New-NetFirewallRule -Name "IGEL-UMS-In-UDP" -DisplayName "IGEL UMS UDP" -Direction Inbound -LocalPort 30001,30002 -Protocol 
 UDP -Action Allow -Group "IGEL Universal Management Suite"
```
