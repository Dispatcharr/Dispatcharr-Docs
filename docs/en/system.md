## Users
From the Users page you can create and manage all Dispatcharr users. There are 3 types of users:

1. Admin
    * Has total access in Dispatcharr
    * XC login enabled only if an XC Password is set for the user
2. Standard User
    * Has access to Dispatcharr UI, but only the Channels, TV Guide, and Settings pages
        * Dispatcharr UI access is granted for all channels
    * May allow access to all Channel Profiles or restrict to a subset
        * Restrictions apply only for access via XC
    * In Settings, only able to change UI settings
    * XC login enabled only if an XC Password is set for the user
    * Optionally hide channels marked as "Mature Content" in user settings
    * Optionally set stream limits in user settings
3. Streamer
    * No access to the Dispatcharr UI
    * This user level is for XC login only
    * Optionally hide channels marked as "Mature Content" in user settings
    * Optionally set stream limits in user settings

* "<i data-lucide="square-plus" style="color: White; width: 18px;"></i> Add User" - Click this button to add a new user
* Actions column
    * <i data-lucide="square-pen" style="color: gold; width: 18px;"></i> edit icon to edit the associated user account
    * Account tab - Set the username, email (optional), first name, last name, and UI password of the user 
    * Permissions tab 
        * User Level - Admin, Standard User, or Streamer (see above)
        * Stream Limit - The number of allowed simultaneous connections (0 for unlimited)
        * Channel Profiles - Which set of channels the user will have access to
        * Allowed Provider Profiles - Limit which M3U accounts this user may use when Dispatcharr hands them a provider URL (Redirect live/catchup via the channel's effective profile, and VOD when the system default is Redirect). Unrestricted allows all profiles. Clearing the list denies all provider profiles
            * Note this setting only takes effect when the `Redirect` stream profile is in use
        * Hide Mature Content - Toggle on to hide channels and VOD marked as mature content (admin users not affected)
        * Enable Catchup - When toggled off this user cannot access timeshift or catchup endpoints, and their channels are not advertised as supporting catchup
        * Enable Movies - Toggle VOD Movie access on/off. Defaults to on
        * Enable Series - Toggle VOD Series access on/off. Defaults to on
        * DVR Access - None: no DVR page or playback. View: watch recordings for channels they can access (default). Manage: create, delete, and manage recordings and rules like an admin for DVR endpoints. Streamer accounts are excluded from DVR
    * EPG Defaults tab - specify how many past and future days of EPG data to include
    * API & XC tab
        * XC Password - (leave blank for no XC access)
        * Output Format Override - Override the system default output format for this user. Clear to use system default
        * Output Profile Override - Pre-delivery transcode profile applied to streams for this user. Clear to use no transcoding
        * Allowed IPs - Restrict all access for this user by IP. Leave empty to inherit global settings
        * API Key - Regenerate or revoke an API key for this user. Buttons to the right of the key allow you to copy the key as a QR code or to the clipboard
    * App Data tab - Third-party apps can store a small JSON blob under a unique key for this user. Clearing removes what that app saved; it does not revoke API keys
* <i data-lucide="square-minus" style="color: red; width: 18px;"></i> delete icon to remove the associated user
* <i data-lucide="link" style="color: white; width: 18px;"></i> copy user-specific XC URLs and/or details to the clipboard

## Logo Manager
From the Logo Manager page you can upload and manage logos.  
!!! info
    Dispatcharr will also automatically scan `/data/logos` for existing files

## Logs
List, view, and download log files

* Click a log to view it in browser
  * Color by severity, filter by level / category / search, auto-refresh, and virtualized scrolling for large files
* The Logs nav entry is omitted when no collector is running

## Settings

### UI Settings
* Table Size - Set the size of the channel rows in "Channels"
* Pin Table Headers - Toggles whether to keep table headers visible when scrolling
* Time format - Set the display of time to either 12 hour or 24 hour format
* Date format - Set your preferred date display format
* Time Zone - Set your preferred time zone
* Web Player Output Profile - Output profile applied when previewing streams in the browser player

### Navigation 
Drag and drop to reorder the sidebar navigation items, or click the <i data-lucide="eye" style="color: LightGray; width: 18px;"></i> to toggle visibility
* System cannot be hidden
* Click the `Reset to Default` button at the bottom of the Navigation section to restore defaults

### Stream Settings
* Default User-Agent - Set the default User-Agent
* Default Stream Profile - Set the default Stream Profile
* Default Output Format - Container format used when proxying streams. MPEG-TS is broadly compatible with media players and devices; fMP4 has better support for modern codecs like AV1 and is preferred by some newer clients. HLS serves a segmented playlist for native Apple players and web playback.
* HDHR Default Output Profile - An output profile that is applied to all HDHR stream URLs by default (can be overwridden by modifying the HDHR output URL). When cleared, streams are served as-is (pass-through)
* HDHR Default Output Format - Override Default Output Format for HDHR stream URLs. Most HDHR clients expect MPEG-TS
* HDHR Tuner Count - Tuner count reported to HDHR clients in discover.json. Auto calculates it from your M3U profiles and custom streams. This does not limit actual connections
* M3U Hash Key - Set how to hash your M3U. This affects the Stale stream cleanup.
    * The default setting hashes on URL. Available options include:
        * Name
        * URL - For XC accounts, the stream hash uses the stable stream_id instead of the URL when hashing, ensuring XC streams maintain their identity and channel associations even when account credentials or server URLs change
        * TVG-ID
        * M3U ID
        * Group
    * The original stream will disappear from Dispatcharr according to your Stale Stream Retention (days) setting for your M3U account
    !!! note
        Make sure to click the `Save` button after making any changes to the M3U Hash Key.
    !!! example
        Your provider regularly changes the names of certain PPV streams, but you have channels set up for these streams and don't want the stream to be deleted due to stale stream cleanup. Since the provider is changing the stream name, but not the URL or TVG-ID, you set your M3U hash key to `URL` and `TVG-ID` only

### Proxy Settings
Each proxy setting affects all stream profiles with the exception of redirect

* Buffering Timeout - Maximum time (in seconds) to wait for buffering before switching streams
* Advanced stream analysis
    * When enabled, buffering detection follows how far the incoming stream falls behind realtime, so slowdowns during playback can be detected instead of relying only on FFmpeg's lifetime speed
    * Buffering is reported when New Client Buffer has been empty for 1 second, and brief empty moments are ignored. Buffering Timeout still controls failover while buffering continues
    * New clients join by stream time behind the live edge, so the join position matches New Client Buffer. Playback starts on a video keyframe when one is available
    * Channel startup waits for stream-time buffer before the channel is ready. Stream Ready Minimum Buffer (default 2 seconds) must fill first, and Stream Ready Buffer Wait (default 3 seconds) limits how long startup then waits for the full New Client Buffer
    * When enabled, Buffering Speed colors the Current Speed badge: green within 2% of that threshold, orange from 5% to 2% below it, and red farther below
    * The live card shows a buffer budget badge: green above half, orange down to empty, and red at 0
    * When disabled, buffering detection and joining new clients keep the previous behavior
    * When Advanced stream analysis measures the provider's initial burst, channel stream advanced stats show Join prebuffer under Technical, as seconds of media ahead of realtime in that burst
* Buffering Speed - Speed threshold below which buffering is detected (1.0 = normal speed)
* Channel Shutdown Delay - Delay in seconds after the last viewer disconnects before the channel is stopped
* New Client Buffer (seconds) - Seconds of received buffer to start behind live when a new client connects (0 = start at live). Note: this is chunk receive time, not video duration

*Advanced settings*

* Stream Startup Timeout - Seconds without data after a connection opens before trying the next stream. Each new connection gets this timeout until it sends data. If there is no other stream to try, the channel keeps waiting up to Channel Initialization Timeout. Keep this shorter than Channel Initialization Timeout so the switch happens before the client is dropped
* Stream Idle Timeout - Seconds without data from a stream that has already sent data before treating it as stalled
* Buffer Chunk TTL - Time-to-live for buffer chunks in seconds (how long stream data is cached)
* Channel Initialization Timeout - How long a channel may spend connecting and cycling through failover streams before giving up during startup
* Client Connect Grace Period - How long a ready channel with no viewers stays up waiting for the first client
* Max Connection Attempts - how many times the live proxy tries to open a stream URL before failing over to the next one
* Stream Retry Timeout - how long channel startup waits for a free provider connection when every active M3U profile is already at its connection limit (for example when a player opens the next channel before the previous connection has finished closing)
* Validate Redirect URLs - Before Redirect handoff, probe the provider URL with a HEAD (then GET) request and try alternate streams if it fails. Disable for providers that close probe connections or add channel-change latency. Failover probing is skipped when disabled

### Stream Profiles
A Stream Profile defines the processing and output parameters Dispatcharr uses when delivering a channel stream. That channel stream may be delivered to a client or further processed by output profiles.

| Stream Profile | [Proxy support <br>(buffer, VPN support, etc.)](/Dispatcharr-Docs/system/#proxy-settings)          | [Fallback stream<br> support](/Dispatcharr-Docs/channels/#fallback-streams)                          | [Stream stats<br> support](/Dispatcharr-Docs/stats/#stats)                                        | System resources      | 
| -------------- | :-----------------------------------------------------------------------: | :-----------------------------------------------------------------------: | :-----------------------------------------------------------------------: | :-------------------: |
| ffmpeg         | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | Low                   |
| Proxy          | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-x" style="color: red; width: 18px;"></i>           | Very low              |
| Redirect       | <i data-lucide="square-x" style="color: red; width: 18px;"></i>           | <i data-lucide="square-x" style="color: red; width: 18px;"></i>           | <i data-lucide="square-x" style="color: red; width: 18px;"></i>           | Very low              |
| streamlink     | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="triangle-alert" style="color: yellow; width: 18px;"></i>  | Low                   |
| VLC            | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="triangle-alert" style="color: yellow; width: 18px;"></i>  | Low                   |
| Custom ffmpeg  | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | Low to Very High      |
| Custom VLC     | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="triangle-alert" style="color: yellow; width: 18px;"></i>  | Low to Very High      |
| yt-dlp         | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | Low                   |

!!! note
    <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> = Full support  
    <i data-lucide="triangle-alert" style="color: yellow; width: 18px;"></i> = Partial support  
    <i data-lucide="square-x" style="color: red; width: 18px;"></i> = Unsupported  

* There are 5 default stream profiles with the ability to create your own custom ones
    * ffmpeg - Dispatcharr will proxy streams via ffmpeg. No transcoding takes place with the default ffmpeg stream profile, it will just remux streams. Uses more system resources than proxy
    * Proxy - Proxies the original streams, allowing you to use Dispatcharr features (redundant streams per channel), and adds a slight buffer to help with stream stability. Uses fewer system resources than ffmpeg. 
        
        !!! note
            Proxy falls back to the ffmpeg default stream profile if the source stream is not mpegts
            
    * Redirect - Redirects the original M3U stream URL to your client. There is no proxying with this profile
    * streamlink - For custom streams based on the services supported by [streamlink](https://streamlink.github.io/)
    * VLC - Dispatcharr will proxy streams via VLC. No transcoding takes place with the default VLC stream profile, it will just remux streams. Uses more system resources than proxy
* Custom Stream Profiles - create your own custom stream profile by clicking the "Add Stream Profile" button on the Settings page
    * Name - a name for your stream profile
    * Command - FFmpeg, Streamlink, VLC, yt-dlp, or Custom
    * Custom Command (only for Custom) - Enter the executable name (e.g. ffmpeg) or full path (e.g. /usr/local/bin/mycmd)
    * Parameters - Set your custom [FFmpeg](https://ffmpeg.org/ffmpeg.html), [Streamlink](https://streamlink.github.io/cli.html), [VLC](https://wiki.videolan.org/VLC_command-line_help/), or [yt-dlp](https://github.com/yt-dlp/yt-dlp?tab=readme-ov-file#output-template) parameters
        * Dispatcharr command line parameters support `{channelName}`,  `{tvgId}`, `{streamUrl}`, `{userAgent}`, and `{channelId}`
    * User-Agent - Set the default user-agent for this stream profile


#### Visual of Stream Profiles
```mermaid
flowchart LR
 subgraph D["Dispatcharr"]
        SP[/"Stream Profile <br> V: HEVC, A: AC3"/]
  end
    PR["`**Provider source stream** <br> V: H264, A: EAC3`"] --> SP
    SP --> CTI(("📺<br/>Tivimate"))
```

### Output Profiles
Output profiles take the output from the stream profile and transcodes for any client that requests an output profile. It allows you to tailor stream output via HDHR URL, M3U URL, and/or per XC user. One transcode process runs per active (channel, profile) pair and all requesting clients share the resulting output buffer.

Unlike stream profiles, output profiles need to use `pipe:0` as the input, and `pipe:1` as the output in ffmpeg parameters. Output must be in MPEG-TS format (-f mpegts).


#### Visual of Output Profiles <span id="visual-output-profiles"></span> [<i data-lucide="link" style="color: Grey; width: 18px;"></i>](#visual-output-profiles)
```mermaid
flowchart TB
 subgraph D["Dispatcharr"]
        SP[/"Stream Profile <br> V: H264, A: AC3"/]
        OU{"Output profile 1 <br> V: HEVC, A: AC3"}
        OU2{"Output profile 2 <br> V: H264, A: AAC"}
  end
    SP --> OU & OU2 & CTI(("📺<br/>Tivimate"))
    OU -- "HDHR-URL/output_profile/1" --> CPL(("Plex"))
    OU -- "M3U-URL?output_profile=1" --> CJE(("Jellyfin"))
    OU2 -- Dispatcharr XC User --> CDW(("🖥️<br/>Dispatcharr Web Player"))
    PR["`**Provider source stream** <br> V: H264, A: EAC3`"] --> SP
```

!!! note "Common use case"
    A profile that converts AC3 audio to AAC for browser and mobile clients while the native stream (AC3 intact) continues to serve Plex/Emby/Jellyfin. 

!!! example
    `-i pipe:0 -c:v libx264 -b:v 2000k -vf scale=-2:720 -c:a copy -f mpegts pipe:1`

### DVR Settings
* Enable Comskip (remove commercials after recording) - Toggle on or off
* Custom comskip.ini path - Enter a custom path or leave blank to use the built-in defaults.
* Select comskip.ini - Click this button to select, upload, and use a custom comskip.ini to dispatcharr
* DVR Output Profile - Output profile applied when capturing a recording. Leave unset to record the source as-is
* Start early (minutes) - Begin recording this many minutes before the scheduled start.
* End late (minutes) - Continue recording this many minutes after the scheduled end.
* TV Path Template - Supports `{show}`, `{season}`, `{episode}`, `{sub_title}`, `{channel}`, `{year}`, `{start}`, `{end}`. Use format specifiers like `{season:02d}`. Relative paths are under your library dir.
* TV Fallback Template - Template used when an episode has no season/episode. Supports `{show}`, `{start}`, `{end}`, `{channel}`, `{year}`.
* Movie Path Template - Supports `{title}`, `{year}`, `{channel}`, `{start}`, `{end}`. Relative paths are under your library dir.
* Movie Fallback Template - Template used when movie metadata is incomplete. Supports `{start}`, `{end}`, `{channel}`.

!!! note 
    <span id="recording-location"></span>[<i data-lucide="link" style="color: Grey; width: 18px;"></i>](#recording-location) Recordings are saved in the `/data/recordings` folder according to your template settings. You may wish to use docker compose bind mounts to save recordings to a different location on your host

    !!! example
        ```yaml
        volumes:
          - dispatcharr_data:/data
          - host_path/media:/data/recordings
        ```

### EPG Settings
* Minimum guide history (days) - Every channel keeps at least this many days of programmes that have already ended. 0 keeps none, unless that channel's catch-up days are higher
* Maximum guide history (days) - Hard cap on how many days of ended programmes are kept, and how far back an EPG client can request
* Default days back - Past days included when a client does not ask and the user has not set Days back. 0 means no past programmes. Cannot exceed the maximum
* Default days forward - Future days included when a client does not ask and the user has not set Days forward. 0 means all stored future programmes

### User-Agents
In the context of IPTV, a user agent is a string of text that identifies the client application (e.g., a player like Kodi or VLC) to the IPTV server. It's included in the HTTP headers of requests sent by the client to the server, informing the server about the type of device and software used to access the IPTV stream. Default Dispatcharr User-Agents are available for VLC, Chrome, and TiviMate.  

* Add your own User-Agent by clicking the "<i data-lucide="square-plus" style="color: White; width: 18px;"></i> Add User-Agent" button on the Settings page
    * Name - a name for your user-agent
    * User-Agent - The text to include for your user-agent string. Optionally use {rand} as a placeholder for a random string per upstream connection
    * Description - (Optional) a description of the user-agent for your own use

### Network Access
Allows you to restrict access to Dispatcharr by CIDR range. You may enter multiple CIDR ranges separated by commas. 0.0.0.0/0 allows all IPs
!!! example
    | CIDR Range     | Number of IPs | Range example                 |
    | -------------- | :-----------: | ----------------------------- |
    | 192.168.1.0/32 | 1             | 192.168.1.0 (single IP)       |
    | 192.168.1.0/24 | 256           | 192.168.1.0 - 192.168.1.255   |
    | 192.168.1.0/16 | 65,536        | 192.168.0.0 - 192.168.255.255 |
    
* M3U / EPG Endpoints - Limit access to M3U, EPG, and HDHR URLs (default setting allows access on local networks only)
* Stream Endpoints - Limit network access to stream URLs, including XC stream URLs
* XC API - Limit access to the XC API
* UI - Limit access to the Dispatcharr UI 
    
!!! tip
    To block access entirely for any of the above, use the address `127.0.0.1/32` (do NOT use for UI!)

### System settings
* Maximum System Events - Configure how many system events (channel start/stop, buffering, etc.) to keep in the database (minimum: 10, maximum: 1000). Events are displayed on the Stats page.
* Persist Logs to File - Write logs to disk for the Logs page (Logs are written to `/data/logs`)
* Maximum Log File Size (MB) - Set the file size limit in MB for log files. The log will be rotated once it grows past this size
* Log Files Kept - How many logs files to keep before the oldest is deleted
* Preferred Region - Set your preferred region
* Auto Import Mapped Files - Toggle on/off auto-importing of M3U files or EPG xml data from /data/epgs and/or /data/m3us
* Enable IP Lookup - Toggle on/off whether to fetch and display the instance's public IP and country flag in the sidebar
* Enable Catchup - When disabled, timeshift and catchup endpoints are blocked for all users, and channels are not advertised as supporting catchup to clients. Catchup capability is still shown in the web UI

### Reverse Proxy Auth
Enable Reverse Proxy Auth to exchange a configured identity header (such as X-Forwarded-User, X-Auth-Request-User, or Cf-Access-Authenticated-User-Email) for standard JWT tokens. 
* Stays disabled until `DISPATCHARR_TRUSTED_PROXIES` explicitly names the proxy
* The proxy must strip client-supplied identity headers before forwarding

### User Limits
* Terminate on Limit Exceeded - Check to enable user stream limits based on the below criteria
* Prioritize Single Client Channels - prefer freeing streams on channels only that user is watching
* Ignore Same-Channel Connections - count multiple connections to the same live channel as one stream toward the limit
* Terminate Oldest - Check to prioritize terminating the oldest stream when limits are exceeded. Unchecked prioritizes the newest stream

### Connection Security
Displays the current TLS encryption status for Redis and PostgreSQL connections. This section is only visible in [modular deployment mode](/Dispatcharr-Docs/installation/#modular-deployment).

* **Encryption** - Whether TLS is enabled for the connection
* **Server Verification** (Redis) / **Verification Mode** (PostgreSQL) - Whether the server's identity is verified using a CA certificate
* **Mutual TLS** - Whether Dispatcharr authenticates to the server using a client certificate

!!! note
    Connection Security is read-only. TLS is configured via environment variables in the docker compose file. See [Connection Security](connection-security.md) in the Advanced section for configuration details.

### Backup & Restore
Create, schedule, and restore backups

* Schedule backups - Enable to set a regular backup schedule
* Advanced (Cron Expression) - Enable to set a cron expression for scheduled backups. Cron expressions allow for more granular control over backup schedules.  

    !!! examples
        `0 3 * * *` - Every day at 3:00 AM  
        `0 2 * * 0` - Every Sunday at 2:00 AM  
        `0 */6 * * *` - Every 6 hours  
        `30 14 1 * *` - 1st of every month at 2:30 PM  
        
* Retention - The number of backups to keep. The oldest backup will be deleted when a new backup is created that exceeds this number. Set as 0 to retain all old backups.  