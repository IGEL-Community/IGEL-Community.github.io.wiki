**backup UDC2 licenses to the UMS server**

Handy if a engineer used a UDC2-token to deploy UDC2 without making a back-up of the token.

```
curl --user 'user:password' -T /license/dsa/licenses/*.lic 'http://<ums-server>:9080/ums_filetransfer/'
```