## Packet Segments
Header - Identification, currently unused

Status - Packet type, determines function

Control 1 - Packet signal, argument for packet type

Control 2 - Packet signal, argument for packet type

## Status
|Value|ID|Function|
|-|-|-|
|0|NULL_BYTE|No Operation|
|1|START_HEADER|Header Extension|
|2|START_TEXT|Text Section|
|3|END_TEXT|Variable-Length Text Section Tail|
|4|END_TRANSMISSION|TODO|
|5|ENQUIRY|Ping|
|6|ACKNOWLEDGE|Positive Response|
|7|WAKEUP|Stop Sleeping|
|14|SHIFT_OUT|TODO|
|15|SHIFT_IN|TODO|
|17|CONTROL_ONE|Special 1|
|18|CONTROL_TWO|Special 2|
|19|CONTROL_THREE|Special 3|
|20|CONTROL_FOUR|Special 4|
|21|NEG_ACKNOWLEDGE|Negative Response|
|22|IDLE|Start Sleeping|
|23|END_TRANSMISSION_BLOCK|TODO|
|24|CANCEL|Connection is closed/to be closed|
|25|END_OF_MEDIUM|TODO|
|26|SUBSTITUTE|Error|
|27|ESCAPE|Disconnect Request|
|28|FILE_SEPARATOR|TODO|
|29|GROUP_SEPARATOR|TODO|
|30|RECORD_SEPARATOR|TODO|
|31|UNIT_SEPARATOR|TODO|
