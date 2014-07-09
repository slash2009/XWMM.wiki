XWMM uses the XBMC json api

#### JSON-RPC API
* [Change Log](http://forum.xbmc.org/showthread.php?tid=98551#pid1358657)
* [Documentation](http://wiki.xbmc.org/index.php?title=JSON-RPC_API)

| Release Name    | API Version | Wiki Documentation | Source Code |
|-----------------|:-----------:|:------------------:|:-----------:|
| Gotham 13.x | [v6.14.3](https://github.com/xbmc/xbmc/blob/Gotham/xbmc/interfaces/json-rpc/ServiceDescription.h#L25) | [XBMC wiki](http://wiki.xbmc.org/index.php?title=JSON-RPC_API/v6) | [source](https://github.com/xbmc/xbmc/blob/Gotham/xbmc/interfaces/json-rpc/) |
| Master (Helix 14.x)          | [v6.16.0](https://github.com/xbmc/xbmc/blob/master/xbmc/interfaces/json-rpc/schema/version.txt) | [XBMC wiki](http://wiki.xbmc.org/index.php?title=JSON-RPC_API/v6) | [source](https://github.com/xbmc/xbmc/blob/master/xbmc/interfaces/json-rpc/) |

#### XBMC Add-on - [Rules](http://wiki.xbmc.org/index.php?title=Add-on_Rules)
* Licensed under [GPL v2](http://www.gnu.org/licenses/gpl-howto.html) or similar.
* Required files in addon:
 - addon.xml must contain correct and valid info / version
 - icon.png must be present (256x256)
 - fanart.jpg must be present (1280x720 or 1920x1080)
 - LICENCE.txt must be present
 - changelog.txt must be present (in reverse chronological order)
