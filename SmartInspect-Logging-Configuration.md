# Overview
The SmartInspectPython package (installed with this integration) can be used to easily debug the integration; furthermore, you can see the logged events as they happen if you have the SmartInspect Redistributable Console application installed.

SmartInspect logging is controlled for the integration by creating a configuration file (e.g. `smartinspect.cfg`) in the Home Assistant `config` folder.  The file contains the logging level (e.g. Debug, Verbose, Message, Warning, Error), the type of connection to log to (e.g. a local file, another computer on the network running the SI Console, both, etc), as well as session-specific colors and logging levels.  See the example below for a sample configuration file.

SmartInspect logging support can be turned on and off without changing code or restarting Home Assistant.

SmartInspect logging CANNOT log data from other applications or Home Assistant base code.  The information logged by the integration is controlled by lines of code embedded in the integration source code.  It's the same thing as using a standard Python logger - it won't log anything unless you tell it to via coding.

# Configure Logging Support Settings File

Add the following lines to a new file named `smartinspect.cfg` and save it to the Home Assistant `config` folder.

``` ini
; smartinspect.cfg
; SmartInspect Configuration File settings.

; SmartInspect Logging Configuration Output settings.
; remove the semi-colon (;) from the line below to enable the option.
; - Log to SmartInspect Console Viewer running on the specified network address.
Connections = tcp(host=192.168.1.1,port=4228,timeout=5000,reconnect=true,reconnect.interval=10s,async.enabled=true)
; - Log to a file, keeping 3 days worth of logs, with a new log file created each day.
;Connections = file(filename=\"./tests/logfiles/logfile.log\", rotate=daily, maxparts=3, append=true)
; - Log to an encrypted file, keeping 3 days worth of logs, with a new log file created each day.
;Connections = "file(filename="./tests/logfiles/logfileEncrypted.sil", encrypt=true, key="1234567890123456", rotate=daily, maxparts=3, append=true)
; - Log to SmartInspect Console Viewer AND to a local log file.
;Connections = tcp(host=192.168.1.1,port=4228,timeout=5000,reconnect=true,reconnect.interval=10s,async.enabled=true), file(filename="/config/smartinspect.sil",rotate=daily,maxparts=3,append=true)

; SmartInspect Logging Configuration General settings.
; - "Enabled" parameter to turn logging on (True) or off (False).
; - "Level" parameter to control the logging level (Debug|Verbose|Message|Warning|Error).
; - "AppName" parameter to control the application name.
Enabled = False 
Level = Verbose
DefaultLevel = Debug
AppName = HA Test Instance

; set defaults for new sessions
; note that session defaults do not apply to the SiAuto.Main session, since
; this session was already added before a configuration file can be loaded. 
; session defaults only apply to newly added sessions and do not affect existing sessions.
SessionDefaults.Active = True
SessionDefaults.Level = Verbose
SessionDefaults.ColorBG = 0xFFFFFF

; configure some individual session properties.
; note that this does not add the session to the sessionmanager; it simply
; sets the property values IF the session name already exists.
;Session.Main.Active = True
;Session.Main.Level = Verbose
;Session.Main.ColorBG = 0xFFFFFF

; configure SoundTouchPlus integration sessions.
Session.bosesoundtouchapi.soundtouchdiscovery.ColorBG = 0xFBD340
Session.bosesoundtouchapi.websockets.soundtouchwebsocket.ColorBG = 0xFBD340
Session.custom_components.soundtouchplus.media_player.ColorBG = 0x40A9FB
Session.custom_components.soundtouchplus.config_flow.ColorBG = 0x1AAE54
Session.custom_components.soundtouchplus.ColorBG = 0x1AAE54
```

# SmartInspect Redistributable Console Viewer

The SmartInspect Redistributable Console Viewer (free) is required to view SmartInspect Log (.sil) formatted log files, as well capture packets via the TcpProtocol or PipeProtocol connections.  The Redistributable Console Viewer can be downloaded from the <a href="https://code-partners.com/offerings/smartinspect/releases/" target="_blank">Code-Partners Software Downloads Page</a>.  Note that the "Redistributable Console Viewer" is a free product, while the "SmartInspect Full Setup" is the Professional level viewer that adds a few more bells and whistles for a fee.  Also note that a Console Viewer is NOT required to view plain text (non .sil) formatted log files.

As of this writing, the SI Redistributable Console can only be installed on a Windows OS computer running on your network.  You can then add a connection to your `smartinspect.cfg` file to route logging activity to the console viewer to the SI Console machine.  This could be on the same machine, or it could be a different machine(s) running any type of OS (e.g. Windows, Unix, Linux, MacOS, etc) that supports the Python SmartInspectPython library.  The SI Console can accept connections from multiple machines, so you can capture logging information from many sources simultaneously.

Here is an example of an SI Console and what it captures:
![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/62161e5c-a299-4ae6-9189-a1c08dd6b188)

