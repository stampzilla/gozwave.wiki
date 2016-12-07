Welcome to the gozwave wiki!


### Notes
How to identify a node:

    [2014-06-02 21:09:35.625] RECEIVED: ( 01 0D 00 04 04 03 07 86 12 03 03 2A 02 01 4B )
    [2014-06-02 21:09:35.625] SENT ACK
    [2014-06-02 21:09:35.626] SETDATA devices.3.data.lastReceived = 0 (0x00000000)
    [2014-06-02 21:09:35.626] SETDATA devices.3.instances.0.commandClasses.134.data = Empty
    [2014-06-02 21:09:35.626] SETDATA devices.3.instances.0.commandClasses.134.data.ZWLib = 3 (0x00000003)
    [2014-06-02 21:09:35.626] SETDATA devices.3.instances.0.commandClasses.134.data.ZWProtocolMajor = 3 (0x00000003)
    [2014-06-02 21:09:35.626] SETDATA devices.3.instances.0.commandClasses.134.data.ZWProtocolMinor = 42 (0x0000002a)
    [2014-06-02 21:09:35.629] SETDATA devices.3.instances.0.commandClasses.134.data.SDK = "4.54.01"
    [2014-06-02 21:09:35.629] SETDATA devices.3.instances.0.commandClasses.134.data.applicationMajor = 2 (0x00000002)
    [2014-06-02 21:09:35.630] SETDATA devices.3.instances.0.commandClasses.134.data.applicationMinor = 1 (0x00000001)
    [2014-06-02 21:09:35.630] SETDATA devices.3.data.ZWLib = 3 (0x00000003)
    [2014-06-02 21:09:35.630] SETDATA devices.3.data.ZWProtocolMajor = 3 (0x00000003)
    [2014-06-02 21:09:35.630] SETDATA devices.3.data.ZWProtocolMinor = 42 (0x0000002a)
    [2014-06-02 21:09:35.632] SETDATA devices.3.data.SDK = "4.54.01"
    [2014-06-02 21:09:35.633] SETDATA devices.3.data.applicationMajor = 2 (0x00000002)
    [2014-06-02 21:09:35.633] SETDATA devices.3.data.applicationMinor = 1 (0x00000001)

https://github.com/OpenZWave/open-zwave/blob/ad0d31e407aca6be328c82e58aa8b4ddcded42a4/cpp/src/command_classes/Version.cpp