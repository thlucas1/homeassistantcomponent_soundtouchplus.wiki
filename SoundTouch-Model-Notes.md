The following are notes on specific models of SoundTouch devices that I put together.  They try to document the various capabilities and limitations of each of the SoundTouch device models that I have tested with and fielded questions for.  

This information will grow over time.  Please send me a message if you have information on SoundTouch models not listed below, or if something is listed incorrectly.

- [SoundTouch 10](#soundtouch-10)
- [SoundTouch 20, Series II](#soundtouch-20-series-ii)
- [SoundTouch 30](#soundtouch-30)
- [SoundTouch 300](#soundtouch-300)
- [SoundTouch 120](#soundtouch-120)
- [SoundTouch 520](#soundtouch-520)
- [SoundTouch Wave System IV](#soundtouch-wave-system-iv)
- [SoundTouch Wireless Adapter](#links-st-wa)

## SoundTouch 10
The SoundTouch 10 supports most features of the integration.  I have 4 of these devices in my home, and regularly use them for testing the integration.

### Links (ST-10)
- [Owners Guide](https://assets.bose.com/content/dam/Bose_DAM/Web/consumer_electronics/global/products/speakers/soundtouch_10_wireless_music_system/pdf/785169_og_soundtouch-10-wireless-system_en.pdf)
- [How To's](https://www.bose.co.uk/en_gb/support/guides/articles/productCode/soundtouch_10/guides.html)
- [Repair](https://www.bose.co.uk/en_gb/support/self_service/service_and_repair_request.html)
- [Troubleshooting](https://www.bose.co.uk/en_gb/support/troubleshooting/articles/productCode/soundtouch_10/troubleshooting.html)


## SoundTouch 20, Series II

### Capabilities
TODO 

### Limitations
- device does not support websockets.  This has been confirmed by owners of this device.  
- does not support recent list caching of played content, as websocket support is not supported.

### Links (ST-20)
- [Owners Guide](https://assets.bose.com/content/dam/Bose_DAM/Web/consumer_electronics/global/products/speakers/soundtouch_20_seriesiii_wireless_music_system/pdf/801086_og_soundtouch-20-wireless-music-system-bundle_en.pdf)
- [Care and Maintenance](https://www.bose.co.uk/en_gb/support/guides/articles/productCode/soundtouch_20/guides.html?category=Care%20and%20maintenance)
- [Repair](https://support.bose.com/s/repair-and-replacement-request?language=en_US)
- [Troubleshooting](https://support.bose.com/s/how-to-page?prodId=01t8c00000OydOQAAZ&type=Troubleshooting&category=sound&index=0&language=en_US)


## SoundTouch 30
TODO


## SoundTouch 300
The SoundTouch 300 supports most features of the integration.  I have 1 of these devices in my home, and regularly use it for testing the integration.

### Links (ST-300)
- [Owners Guide](https://assets.bose.com/content/dam/Bose_DAM/Web/consumer_electronics/global/products/speakers/st_300_product_page/pdf/788924_qsg_soundtouch-300-soundbar_ml_eu.pdf)
- [Downloads](https://www.bose.co.uk/en_gb/support/products/bose_home_theater_support/bose_soundbar_and_1_speaker_home_theater_support/bose-soundtouch-300-soundbar/manuals_downloads.html)
- [How To's](https://www.bose.co.uk/en_gb/support/guides/articles/productCode/soundtouch_300_pkg/guides.html)
- [Repair](https://www.bose.co.uk/en_gb/support/self_service/service_and_repair_request.html)
- [Troubleshooting](https://www.bose.co.uk/en_gb/support/troubleshooting/articles/productCode/soundtouch_300_pkg/troubleshooting.html)


## SoundTouch 120
The CineMate 120 Home Theater System utilizes the SoundTouch Wireless Adapter to provide limited functionality.  Per the manual (see [links](#links-st-120)) ... "Once you have set up SoundTouch, you can use the remote to control a subset of features on your system".

Refer to the [SoundTouch Wireless Adapter](#soundtouch-wireless-adapter) section of this document for more information on the capabilities and limitations of the SoundTouch Wireless Adapter.

### Capabilities
None of the following have been verified, but I suspect they behave the same as the ST-520 device since they both use the SoundTouch Wireless Adapter.
- control power on \ off via `media_player.turn_on\turn_off` services.
- control volume up \ down \ mute via `media_player.volume_up\down\mute` services.
- control playback via the `media_player.media_play\pause\stop\next\etc` services (play, pause, stop, skip to the next track, etc).
- play Presets via the `soundtouchplus.remote_keypress` service.
- control source switch to inputs on the Wireless Adapter via `media_player.select_source` service (e.g. BLUETOOTH, AIRPLAY, etc).

### Limitations
- cannot switch to sources on the 120 main console via `media_player.select_source` service (e.g. AUX, HDMI1-5, etc).

### Links (ST-120)
- [Owners Guide](https://assets.bose.com/content/dam/Bose_DAM/Web/consumer_electronics/global/products/speakers/cinemate_120_home_theater_system/pdf/cinemate_120_PDF_ownersguide_MULTI.pdf)
- [Downloads](https://www.bose.co.uk/en_gb/support/products/bose_home_theater_support/bose_soundbar_and_1_speaker_home_theater_support/cinemate-120-home-theater-system/manuals_downloads.html)
- [How To's](https://www.bose.co.uk/en_gb/support/guides/articles/productCode/cinemate_120/guides.html)
- [Repair](https://www.bose.co.uk/en_gb/support/self_service/service_and_repair_request.html)
- [Troubleshooting](https://www.bose.co.uk/en_gb/support/troubleshooting/articles/productCode/cinemate_120/troubleshooting.html) 


## SoundTouch 520
The SoundTouch 520 5.1 Home Cinema System utilizes the SoundTouch Wireless Adapter to provide limited functionality.  Per the manual (see [links](#links-st-520)) ... "Once you have set up SoundTouch, you can use the remote to control a subset of features on your system".

Refer to the [SoundTouch Wireless Adapter](#soundtouch-wireless-adapter) section of this document for more information on the capabilities and limitations of the SoundTouch Wireless Adapter.

### Capabilities
All of the following have been verified with service calls via the HA `Developer Tools \ Services` tab by 520 owners (thank you [Bingo2023](https://github.com/Bingo2023)).
- control power on \ off via `media_player.turn_on\turn_off` services.
- control volume up \ down \ mute via `media_player.volume_up\down\mute` services.
- control playback via the `media_player.media_play\pause\stop\next\etc` services (play, pause, stop, skip to the next track, etc).
- play Presets via the `soundtouchplus.remote_keypress` service.
- control source switch to inputs on the Wireless Adapter via `media_player.select_source` service (e.g. BLUETOOTH, AIRPLAY, etc).

### Limitations
- cannot switch to sources on the 520 main console via `media_player.select_source` service (e.g. AUX, HDMI1-5, etc).

### Links (ST-520)
- [Owners Guide](https://assets.bose.com/content/dam/Bose_DAM/Web/consumer_electronics/global/products/speakers/soundtouch_series_ii_wireless_adapter/pdf/og_st_adapter_ii_ST120-130-220-520_ENG_DAN_GER_DUT_SPA_FIN_FRE_ITA_HUN_POL_POR_SWE_THAI_KOR_CHI_JAP_ARA.pdf)
- [Downloads](https://www.bose.co.uk/en_gb/support/products/bose_home_theater_support/bose_5_speaker_home_theater_support/soundtouch-520-home-theater-system/manuals_downloads.html)
- [How To's](https://www.bose.co.uk/en_gb/support/guides/articles/productCode/soundtouch_520/guides.html)
- [Repair](https://www.bose.co.uk/en_gb/support/self_service/service_and_repair_request.html)
- [Troubleshooting](https://www.bose.co.uk/en_gb/support/troubleshooting/articles/productCode/soundtouch_520/troubleshooting.html)


## SoundTouch Wave System IV
The SoundTouch Wave System IV ... TODO UPDATE

 utilizes the SoundTouch Wireless Adapter to provide limited functionality.  Per the manual (see [links](#links-st-520)) ... "Once you have set up SoundTouch, you can use the remote to control a subset of features on your system".

Refer to the [SoundTouch Wireless Adapter](#soundtouch-wireless-adapter) section of this document for more information on the capabilities and limitations of the SoundTouch Wireless Adapter.

### Capabilities
All of the following have been verified with service calls via the HA `Developer Tools \ Services` tab by 520 owners (thank you [Bingo2023](https://github.com/Bingo2023)).
- control power on \ off via `media_player.turn_on\turn_off` services.
- control volume up \ down \ mute via `media_player.volume_up\down\mute` services.
- control playback via the `media_player.media_play\pause\stop\next\etc` services (play, pause, stop, skip to the next track, etc).
- play Presets via the `soundtouchplus.remote_keypress` service.
- control source switch to inputs on the Wireless Adapter via `media_player.select_source` service (e.g. BLUETOOTH, AIRPLAY, etc).

### Limitations
- cannot switch to sources on the 520 main console via `media_player.select_source` service (e.g. AUX, HDMI1-5, etc).

### Links (ST-520)
- [Owners Guide](https://assets.bose.com/content/dam/Bose_DAM/Web/consumer_electronics/global/products/speakers/wave_soundtouch_music_system_iv/pdf/785177_og_wave-soundtouch-music-system-bundle_en.pdf)
- [Downloads](https://www.bose.co.uk/en_gb/support/products/bose_speakers_support/bose_smarthome_speakers_support/wave-soundtouch-music-system/manuals_downloads.html)
- [How To's](https://www.bose.co.uk/en_gb/support/guides/articles/productCode/wms_soundtouch_4/guides.html)
- [Repair](https://www.bose.co.uk/en_gb/support/self_service/service_and_repair_request.html)
- [Troubleshooting](https://www.bose.co.uk/en_gb/support/troubleshooting/articles/productCode/wms_soundtouch_4/troubleshooting.html)


## SoundTouch Wireless Adapter
The SoundTouch Wireless Adapter is an add-on product that can be purchased to add SoundTouch capabilities to some of the older Bose devices (e.g. Cinemate, Companion, etc).  

What I have found (thus far) is that the SoundTouch Wireless Adapter box simply adds SoundTouch sources (e.g. Bluetooth, Pandora, Spotify, TuneIn, etc) that get fed into the main console (ST-120, ST-520, etc) via the dedicated "Bose Link" input.  Note that the main console sources (e.g. AUX, HDMI1-5, etc) are not controllable from the SoundTouch WebServices API for these devices (only the Wireless Adapter sources are controllable).  

For example, you cannot switch to the console's HDMI 1 input via the soundtouchplus integration nor via services calls (e.g. `media_player.select_source`).  

You can switch to the `LOCAL` source (e.g. the dedicated SoundTouch input) like so:
```
# select dedicated SoundTouch source.
service: media_player.select_source
data:
  source: LOCAL
target:
  entity_id: media_player.soundtouch_520_1
```

### User Notes
2024/01/11 - [zdale59](https://community.home-assistant.io/u/zdale59) - [Community Forum](https://community.home-assistant.io/t/bose-soundtouchplus-custom-component/633638/45) post ...

_FYI for anyone who has the Bose 520, cinemate, ST-520, or whatever name may be referenced, it would appear the 412451 is the SoundTouch wireless adapter version 1. This adapter was limited using HA. Some features worked. However I just upgraded to version 2 adapter the model number ends with “SM2”. This adapter adds Bluetooth and gives more options within HA.  You still will not be able to control local source selection like TV, AUX, etc, but everything else seems to be great!_

### Capabilities
- control power on \ off via `media_player.turn_on\turn_off` services.
- control volume up \ down \ mute via `media_player.volume_up\down\mute` services.
- control playback via the `media_player.media_play\pause\stop\next\etc` services (play, pause, stop, skip to the next track, etc).
- play Presets via the `soundtouchplus.remote_keypress` service.
- control source switch to inputs on the Wireless Adapter via `media_player.select_source` service (e.g. BLUETOOTH, SPOTIFY, TUNEIN, etc).

### Limitations
- cannot switch to sources on the main console via `media_player.select_source` service (e.g. AUX, HDMI1-5, etc).
- state simply reports as `unknown` when the `LOCAL` source is selected.  This is not considered a bug, as the Wireless Adapter does not report any detailed nowplaying information when `SOURCE="LOCAL"` (hence the unknown status). It's state is not off, but is unknown (e.g. it could be playing, paused, etc, but we don't know because it can't tell us that information).

### Links (ST-WA)
- [Owners Guide, Series II](https://assets.bose.com/content/dam/Bose_DAM/Web/consumer_electronics/global/products/speakers/soundtouch_series_ii_wireless_adapter/pdf/st_sII_wireless_adapter_PDF_ownersguide.pdf)
- [Owners Guide, Series I](https://assets.bose.com/content/dam/Bose_DAM/Web/consumer_electronics/global/products/speakers/SoundTouch%20Series%20I%20Adapter%20-%20non-Airplay/pdf/og_st_adapter_cm_sm1_ENG_DAN_GER_DUT_SPA_FIN_FRE_ITA_HUN_POL_POR_SWE_THAI_KOR_CHI_JAP_ARA.pdf)