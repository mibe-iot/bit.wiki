## Bit Device naming
Bit device name should be received from `thinker` device via BLE service characteristic.

## Bit Device topics
Bit device topic should be started with bit device name, should contain `/` symbol, should contain device specific subtopic which depends on bit device hardware or capabilities: \
Example: ```<name>/<device specific topic>```