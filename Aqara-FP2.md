After a reset, the Aqara FP2 has no information to join a WiFi network.
I think advertises itself over BLE, as HomeKit can see it as a pair-able device.

Pairing the FP2 from Apple's Home seems to fail, but pairing from the Aqara app seems to work reliably.
Upon adding the device in the Aqara app (on an iOS device), it runs through the HomeKit pairing dialogues.
During this setup, the WiFi on the FP2 is configured, and it starts announcing itself as HomeKit accessory over mDNS.

Next, the Aqara app binds the FP2 to the Aqara Internet-of-Things (AIOT) service on the Internet.
In case this fails, or when the FP2 is removed from the Aqara app, the app will (re-)detect the FP2 on startup, and offer once again to bind it.
After binding, the FP2 communicates intensively with the AIOT server.
This traffic is encrypted, and I haven't been able to analyse it.
The communication between the Aqara app and the FP2 seems to run through this AIOT server, but the HomeKit feature runs locally.
The zone configuration seems to be stored persistently on the FP2, and survives a device reset.

The HomeKit pairing seems independent from the AIOT binding.
After _revoking the authorization of Device Privacy Agreement_ in the Aqara app, the FP2 no longer communicates with the IOT service and can no longer be configured from the Aqara app.
Upon restart, the app (re-)detects the FP2 and offers once again to bind it.

# HomeKit
Once paired with Homekit, The Aqara FP2 exposes itself to HomeKit as a single WiFi accessory.

It advertises itself over mDNS as a HomeKit accessory.
The ID (fake MAC address) and port seem to change on reset, as does the four-digit hex number name suffix, used in the mDNS advertisement.

After unpairing the FP2 from HomeKit, it continues to advertise itself over mDNS, now as a pair-able accessory.
However, if it's not paired within a couple of minutes, it stops advertising, while remaining joined to the WiFi network.
Consequently, it remains accessible from the Aqara app (as long as it's bound to the AIOT server), but is no longer visible to HomeKit.
The only way to re-join the FP2 to HomeKit is to reset it.

When both the HomeKit pairing and AIOT binding are removed, the device LED blinks yellow, as after reset.

The IIDs for the services and characteristics exposed by the FP2 seem to be fixed (even across device resets).
This page lists them for reference, but it's probably best to assume they might change, e.g. with newer device firmware.

## Services
The Aqara FP2 carries the following HomeKit services:

Service | UUID | IID
-- | -- | --
[_Accessory Information_](#accessory-information) | `0000003E-0000-1000-8000-0026BB765291` | 0x0001
[_Protocol Information_](#protocol-information) | `000000A2-0000-1000-8000-0026BB765291` | 0x0010
[_WiFi Transport_](#wifi-transport) | `0000022A-0000-1000-8000-0026BB765291` | 0x0040
[_Accessory Runtime Information_](#accessory-runtime-information) | `00000239-0000-1000-8000-0026BB765291` | 0x0A00
[_Firmware Update_](#firmware-update)* | `9715BF53-AB63-4449-8DC7-2785D617390A` | 0x0050
[_AIOT_](#aiot)* | `F49132D1-12DF-4119-87D3-A93E8D68531E` | 0x0060
[_Light Sensor_](#light-sensor) | `00000084-0000-1000-8000-0026BB765291` | 0x0A70
[_Occupancy Sensor_](#occupancy-sensor) | `00000086-0000-1000-8000-0026BB765291` | 0x0A80

After detection zones have been configured (in the Aqara app), an additional _Occupancy Sensor_ service per zone is exposed.
The IID of these services seems to be `0x0A80 | zoneNumber << 2`, so 0x0A84 for zone 1, 0x0A88 for zone 2, etc.

### _Accessory Information_
The standard _Accessory Information_ service carries the following characteristics:

Characteristic | UUID | IID | format | perms | value
-- | -- | -- | -- | -- | --
_Identify_ | `00000014-0000-1000-8000-0026BB765291` | 0x0002 | bool | w | write-only
_Manufacturer_ | `00000020-0000-1000-8000-0026BB765291` | 0x0003 | string | r | `"Aqara"`
_Model_ | `00000021-0000-1000-8000-0026BB765291` | 0x0004 | string | r | `"PS-S02D"`
_Name_ | `00000023-0000-1000-8000-0026BB765291` | 0x0005 | string | r | `"Presence-Sensor-FP2-XXXX"`
_Serial Number_ | `00000030-0000-1000-8000-0026BB765291` | 0x0006| string | r | `"54EF44XXXXXX"`<br>(the WiFi MAC address)
_Firmware Revision_ | `00000052-0000-1000-8000-0026BB765291` | 0x0007 | string | r | `"1.1.7"`
_Hardware Revision_ | `00000053-0000-1000-8000-0026BB765291` | 0x0008 | string | rh | `"1.0.0"`
_Unknown_* | `34AB8811-AC7F-4340-BAC3-FD6A85F9943B` | 0x0009| string | r | `"6.1;6.1"`
_Product Data_ | `00000220-0000-1000-8000-0026BB765291` | 0x000A | data | r | `xDsGOzOmv1k=`

### _Protocol Information_
The standard _Protocol Information_ service carries the following characteristic:

Characteristic | UUID | IID | format | perms | value
-- | -- | -- | -- | -- | --
_Version_ | `00000037-0000-1000-8000-0026BB765291` | 0x0012 | string | r | `"1.1.0"`

### _WiFi Transport_
The standard _WiFi Transport_ service carries the following characteristics:

Characteristic | UUID | IID | format | perms | value
-- | -- | -- | -- | -- | --
_Current Transport_ | `0000022B-0000-1000-8000-0026BB765291` | 0x0042 | bool | w | `true`
_WiFi Capabilities_ | `0000022C-0000-1000-8000-0026BB765291` | 0x0043 | uint32 | r | `9`
_WiFi Configuration Control_ | `0000022D-0000-1000-8000-0026BB765291` | 0x0044 | tlv8 | rwe |

I think this service is used while pairing the device to HomeKit, to set the WiFi configuration.

### _Accessory Runtime Information_
The standard _Accessory Runtime Information_ service carries the following characteristic:

Characteristic | UUID | IID | format | perms | value
-- | -- | -- | -- | -- | --
_Ping_ | `0000023C-0000-1000-8000-0026BB765291` | 0x0A02 | data | r |

### _Firmware Update_
The custom _Firmware Update_ service carries the following characteristics:

Characteristic | UUID | IID | format | perms | value
-- | -- | -- | -- | -- | --
_Firmware Update Status_* | `7D943F6A-E052-4E96-A176-D17BF00E32CB` | 0x0051 | int | reh | `-1`
_Firmware Update URL_* | `A45EFD52-0DB5-4C1A-9727-513FBCD8185F` | 0x0052 | string | wh
_Firmware Update Checksum_* | `40F0124A-579D-40E4-865E-0EF6740EA64B` | 0x0053 | string | wh
_Firmware Version_* | `96BF5F20-2996-4DB6-8D65-0E36314BCB6D` | 0x0055 | string | rh | `"1.1.7`"
_Device Model_* | `36B7A28B-3200-4783-A3FB-6714F11B1417` | 0x0054 | string | rh | `"lumi.motion.agl001"`
_Selected IoT Platform_* | `F5329CB1-A50B-4225-BA9B-331449E7F7A9` | 0x0056 | uint8 | rh | `1`

### _AIOT_
The custom _AIOT_ service carries the following characteristics:

Characteristic | UUID | IID | format | perms | value
-- | -- | -- | -- | -- | --
_Name_ | `00000023-0000-1000-8000-0026BB765291` | 0x0065 | string | rh | `"AIOT"`
_Country Domain_* | `25D889CB-7135-4A29-B5B4-C1FFD6D2DD5C` | 0x0061 | string | rwh | `"aiot-coap.aqara.cn"`
_AIOT did_* | `C7EECAA7-91D9-40EB-AD0C-FFDDE3143CB9` | 0x0062 | string | rh | `"lumi1.54ef44xxxxxx"`<br>(based on WiFi MAC address)
_AIOT bindkey_* | `80FA747E-CB45-45A4-B7BE-AA7D9964859E` | 0x0063 | string | wh |
_AIOT bindstate_* | `C3B8A329-EF0C-4739-B773-E5B7AEA52C71` | 0x0064 | bool | rh | `true`

### _Light Sensor_
The standard _Light Sensor_ service carries the following characteristics:

Characteristic | UUID | IID | format | perms | value
-- | -- | -- | -- | -- | --
_Name_ | `00000023-0000-1000-8000-0026BB765291` | 0x0A71 | string | r
_Current Ambient Light Level_ | `0000006B-0000-1000-8000-0026BB765291`| 0x0A72 | float | re

### _Occupancy Sensor_
The standard _Occupancy Sensor_ services carry the following characteristics:

Characteristic | UUID | IID | format | perms | value
-- | -- | -- | -- | -- | --
_Name_ | `00000023-0000-1000-8000-0026BB765291` | 0x0A81 | string | r
_Occupancy Detected_ | `00000071-0000-1000-8000-0026BB765291` | 0x0A82 | uint8 | re
_Sensor Index_* | `C8622A33-826A-4DD3-9BE9-D496361F29BB` | 0x0A83 | uint8 | rh

The _Sensor Index_ is `0` for the main sensor and the zone number for sensors corresponding to detection zones.