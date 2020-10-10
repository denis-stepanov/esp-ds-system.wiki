### Motivation
After having written a few relatively complex ESP8266 programs, I realized that, in spite of relying heavily on external libraries, there is still a good amount of "glue" code needed, which does external library integration, and is not much dependent on what the program is doing. One early example was WiFiManager integration and launching with a button long press. Thus, when a new project was created, successful pieces of code were copied from older sketches, sometimes modified on the way. Not all programs needed the same functionality. This lead to a situation where useful functions got scattered across multiple sketches, which made maintenance of such code difficult. So I started to put it together in some reusable form.

This "glue" code can be done in many ways; the version of mine, of course, reflects a lot my personal preferences. Nevertheless, I decided to publish it hoping it could be useful to someone else.

### Design
Library design is described [here](wiki/Design).

### System Capabilities

<table>
<tr>
<th>Capability</th>
<th>Description</th>
<th>Implemented with</th>
</tr>
<tr>
<td><a href="wiki/DS_CAP_APP_ID">DS_CAP_APP_ID</a></td>
<td>Application identification</td>
<td>Built-in</td>
</tr>
<tr>
<td><a href="wiki/DS_CAP_APP_LOG">DS_CAP_APP_LOG</a></td>
<td>Application log and log browser</td>
<td>Built-in</td>
</tr>
<tr>
<td><a href="wiki/DS_CAP_BUTTON">DS_CAP_BUTTON</a></td>
<td>On-board button</td>
<td><a href="https://github.com/bxparks/AceButton">AceButton</a></td>
</tr>
<tr>
<td><a href="wiki/DS_CAP_MDNS">DS_CAP_MDNS</a></td>
<td>Multicast DNS</td>
<td><a href="https://github.com/esp8266/Arduino">ESP8266 Arduino Core</a></td>
</tr>
<tr>
<td><a href="wiki/DS_CAP_SYS_FS">DS_CAP_SYS_FS</a></td>
<td>File system</td>
<td><a href="https://github.com/esp8266/Arduino">ESP8266 Arduino Core</a></td>
</tr>
<tr>
<td><a href="wiki/DS_CAP_SYS_LED">DS_CAP_SYS_LED</a></td>
<td>On-board LED</td>
<td><a href="https://github.com/jandelgado/jled">JLed</a></td>
</tr>
<tr>
<td><a href="wiki/DS_CAP_SYS_LOG">DS_CAP_SYS_LOG</a></td>
<td>System log</td>
<td><a href="https://github.com/esp8266/Arduino">ESP8266 Arduino Core</a></td>
</tr>
<tr>
<td><a href="wiki/DS_CAP_SYS_LOG_HW">DS_CAP_SYS_LOG_HW</a></td>
<td>System log on hardware serial line</td>
<td><a href="https://github.com/esp8266/Arduino">ESP8266 Arduino Core</a></td>
</tr>
<tr>
<td><a href="wiki/DS_CAP_SYS_NETWORK">DS_CAP_SYS_NETWORK</a></td>
<td>Networking (Wi-Fi)</td>
<td><a href="https://github.com/esp8266/Arduino">ESP8266 Arduino Core</a></td>
</tr>
<tr>
<td><a href="wiki/DS_CAP_SYS_RESET">DS_CAP_SYS_RESET</a></td>
<td>Reset information</td>
<td><a href="https://github.com/esp8266/Arduino">ESP8266 Arduino Core</a></td>
</tr>
<tr>
<td><a href="wiki/DS_CAP_SYS_RTCMEM">DS_CAP_SYS_RTCMEM</a></td>
<td>RTC memory</td>
<td><a href="https://github.com/esp8266/Arduino">ESP8266 Arduino Core</a></td>
</tr>
<tr>
<td><a href="wiki/DS_CAP_SYS_TIME">DS_CAP_SYS_TIME</a></td>
<td>System time</td>
<td><a href="https://github.com/esp8266/Arduino">ESP8266 Arduino Core</a></td>
</tr>
<tr>
<td><a href="wiki/DS_CAP_SYS_UPTIME">DS_CAP_SYS_UPTIME</a></td>
<td>Uptime calculation</td>
<td><a href="https://github.com/YiannisBourkelis/Uptime-Library">Uptime-Library</a></td>
</tr>
<tr>
<td><a href="wiki/DS_CAP_WEBSERVER">DS_CAP_WEBSERVER</a></td>
<td>Web server</td>
<td><a href="https://github.com/esp8266/Arduino">ESP8266 Arduino Core</a></td>
</tr>
<tr>
<td><a href="wiki/DS_CAP_WIFIMANAGER">DS_CAP_WIFIMANAGER</a></td>
<td>W-Fi configuration at runtime</td>
<td><a href="https://github.com/tzapu/WiFiManager">WiFiManager</a></td>
</tr>
</table>
