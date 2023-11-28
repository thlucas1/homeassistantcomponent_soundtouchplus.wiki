# Introduction to WebServices API

Each SoundTouch device hosts a webservices API, which responds to standard http GET and POST requests on port 8090 of the IPv4 address assigned to the device.  The webservices API can be accessed using a standard browser (e.g. Chrome, Edge, FireFox, etc) for endpoints that retrieve data, or via advanced utilities (e.g. PostMan, curl, etc) for endpoints that allow settings to be updated via POST methods.

If you have not done so, it would be best to assign ALL of your SoundTouch speakers their own static IPv4 address.  This makes it much easier to diagnose problems in the future, as well as avoids confusion on what IPv4 address is assigned to which device.  Some applications may require static addresses as well (e.g. Home Assistant, etc).  Refer to you router documentation on how to configure static IPv4 addresses for attached devices - it usually involves knowing the MAC address of your device, and what IPv4 address you want to assign to it.

Once you have your static IPv4 addresses defined for your speakers, it's very simple to query the status of each speaker.  For example, let's say you have two SoundTouch devices and assign them to static IPv4 addresses like so: 
```
192.168.1.130 = ST-300 Wired SoundBar Speaker with SubWoofer  
192.168.1.131 = ST-10 Wireless Speaker  
```
You can then browse to the IPv4 address of each speaker to view the details:  

_Figure 1 - ST-10 Wireless Speaker Information_
```
http://192.168.1.131:8090/info
```
```
<?xml version="1.0" encoding="UTF-8" ?>
<info deviceID="9070658C9D4A">
    <name>SoundTouch 10</name>
    <type>SoundTouch 10</type>
    <margeAccountUUID>6146078</margeAccountUUID>
    <components>
        <component>
            <componentCategory>SCM</componentCategory>
            <softwareVersion>27.0.6.46330.5043500 epdbuild.trunk.hepdswbld04.2022-08-04T11:20:29</softwareVersion>
            <serialNumber>P7277179802739342030120</serialNumber>
        </component>
        <component>
            <componentCategory>PackagedProduct</componentCategory>
            <softwareVersion>27.0.6.46330.5043500 epdbuild.trunk.hepdswbld04.2022-08-04T11:20:29</softwareVersion>
            <serialNumber>069234P72787710AE</serialNumber>
        </component>
    </components>
    <margeURL>https://streaming.bose.com</margeURL>
    <networkInfo type="SCM">
        <macAddress>9070658C9D4A</macAddress>
        <ipAddress>192.168.1.131</ipAddress>
    </networkInfo>
    <networkInfo type="SMSC">
        <macAddress>341513FBEEAE</macAddress>
        <ipAddress>192.168.1.131</ipAddress>
    </networkInfo>
    <moduleType>sm2</moduleType>
    <variant>rhino</variant>
    <variantMode>normal</variantMode>
    <countryCode>US</countryCode>
    <regionCode>US</regionCode>
</info>
```
_Figure 2 - ST-300 Wired SoundBar Speaker with SubWoofer Information_
```
http://192.168.1.130:8090/info
```
```
<?xml version="1.0" encoding="UTF-8" ?>
<info deviceID="E8EB11B9B723">
    <name>Bose SoundTouch 300</name>
    <type>SoundTouch 300</type>
    <margeAccountUUID>6146078</margeAccountUUID>
    <components>
        <component>
            <componentCategory>SCM</componentCategory>
            <softwareVersion>27.0.6.46330.5043500 epdbuild.trunk.hepdswbld04.2022-08-04T11:20:29</softwareVersion>
            <serialNumber>e8eb11b9b723</serialNumber>
        </component>
        <component>
            <componentCategory>PackagedProduct</componentCategory>
            <softwareVersion>1.16.7.5043495</softwareVersion>
            <serialNumber>073992P72221440AE</serialNumber>
        </component>
        <component>
            <componentCategory>F0</componentCategory>
            <softwareVersion>1.8.1.12410</softwareVersion>
            <serialNumber>n/a</serialNumber>
        </component>
        <component>
            <componentCategory>BLOB</componentCategory>
            <softwareVersion>1.16.7.5043495</softwareVersion>
            <serialNumber>n/a</serialNumber>
        </component>
        <component>
            <componentCategory>BASS</componentCategory>
            <softwareVersion>01.09.15</softwareVersion>
            <serialNumber>n/a</serialNumber>
        </component>
        <component>
            <componentCategory>LPM</componentCategory>
            <softwareVersion>1.16.7.12619: 2021-06-15T12:16:01 (Release)</softwareVersion>
            <serialNumber>n/a</serialNumber>
        </component>
        <component>
            <componentCategory>LPMBL</componentCategory>
            <softwareVersion>1.0.0.7617</softwareVersion>
            <serialNumber>n/a</serialNumber>
        </component>
        <component>
            <componentCategory>LLW</componentCategory>
            <softwareVersion>25</softwareVersion>
            <serialNumber>n/a</serialNumber>
        </component>
    </components>
    <margeURL>https://streaming.bose.com</margeURL>
    <networkInfo type="SCM">
        <macAddress>E8EB11B9B723</macAddress>
        <ipAddress>192.168.1.130</ipAddress>
    </networkInfo>
    <networkInfo type="SMSC">
        <macAddress>D43639610922</macAddress>
        <ipAddress>192.168.1.130</ipAddress>
    </networkInfo>
    <moduleType>sm2</moduleType>
    <variant>ginger</variant>
    <variantMode>noap</variantMode>
    <countryCode>US</countryCode>
    <regionCode>US</regionCode>
</info>
```

Did you notice that the ST-300 speaker information details contained more output than the ST-10 speaker information output?  It's because the ST-300 has more capabilities than the ST-10, as it has the soundbar and subwoofer components, tone controls, HDMI CEC features, etc.  The point being, not all SoundTouch devices have (nor support) the same capabilities.  

We will talk more about that in the next section of this document.

# Device Capabilities

SoundTouch devices can support different features between devices; which features a device supports can be determined by querying the `/capabilities` and `/supportedURLs` webservice API endpoints. The output of these service calls will determine if the device is capable of supporting a given feature or not.

The following shows the webservices API command output generated from two different SoundTouch devices, an ST-10 Wireless Bookshelf Speaker, and an ST-300 SoundBar with Wireless Subwoofer. Notice the differences in the `<capability name=...` items, as well as the `<networkConfig>` child nodes.

_Figure 1 - ST-10 Wireless Speaker Capabilities_
```
http://192.168.1.131:8090/capabilities
```
```
<?xml version="1.0" encoding="UTF-8" ?>
<capabilities deviceID="9070658C9D4A">
    <networkConfig>
        <dualMode>true</dualMode>
        <wsapiproxy>true</wsapiproxy>
        <allInterfacesSupported />
        <wlanInterfaces />
        <security />
    </networkConfig>
    <dspCapabilities>
        <dspMonoStereo available="false" />
    </dspCapabilities>
    <lightswitch>false</lightswitch>
    <clockDisplay>false</clockDisplay>
    <capability name="systemtimeout" url="/systemtimeout" info="" />
    <capability name="rebroadcastlatencymode" url="/rebroadcastlatencymode" info="" />
    <lrStereoCapable>true</lrStereoCapable>
    <bcoresetCapable>false</bcoresetCapable>
    <disablePowerSaving>true</disablePowerSaving>
</capabilities>
```
_Figure 2 - ST-300 Wired SoundBar Speaker with SubWoofer Capabilities_
```
http://192.168.1.131:8090/capabilities
```
```
<?xml version="1.0" encoding="UTF-8" ?>
<capabilities deviceID="E8EB11B9B723">
    <networkConfig>
        <dualMode>true</dualMode>
        <wsapiproxy>true</wsapiproxy>
        <allInterfacesSupported />
        <wlanInterfaces />
        <security />
    </networkConfig>
    <dspCapabilities>
        <dspMonoStereo available="false" />
    </dspCapabilities>
    <lightswitch>false</lightswitch>
    <clockDisplay>false</clockDisplay>
    <capability name="audiodspcontrols" url="/audiodspcontrols" info="" />
    <capability name="audiospeakerattributeandsetting" url="/audiospeakerattributeandsetting" info="" />
    <capability name="productcechdmicontrol" url="/productcechdmicontrol" info="" />
    <capability name="producthdmiassignmentcontrols" url="/producthdmiassignmentcontrols" info="" />
    <capability name="audioproducttonecontrols" url="/audioproducttonecontrols" info="" />
    <capability name="audioproductlevelcontrols" url="/audioproductlevelcontrols" info="" />
    <capability name="systemtimeoutcontrol" url="/systemtimeoutcontrol" info="" />
    <capability name="rebroadcastlatencymode" url="/rebroadcastlatencymode" info="" />
    <lrStereoCapable>false</lrStereoCapable>
    <bcoresetCapable>false</bcoresetCapable>
    <disablePowerSaving>false</disablePowerSaving>
</capabilities>
```

The ST-300 has more capabilities than the ST-10, as it has the soundbar and subwoofer components, tone controls, HDMI CEC features, etc.  Versus the ST-10, which is simply a wireless bookshelf speaker.

