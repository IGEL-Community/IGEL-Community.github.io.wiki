# Registry

## Avoid roaming within the same network

UDLXV5+

if your WLAN is handling roaming

> network.interfaces.wirelesslan.device0.lock_initial [x]

## Do not wait for interfaces to come up

UDLXV5+

> network.global.waitfor_interfaces [ ]

## Disable 802.11n on WIFI

> network.interfaces.wirelesslan.device0.driver.chain_num [1]

> network.interfaces.wirelesslan.device0.driver.disable_ht [true]