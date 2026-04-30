# Luanti CheckUser System prototype planning

The CheckUser system collects IP addresses, protocol and formspec versions, average round-trip time, language code, version strings, and window sizes from clients for checking whether two accounts are possessed by the same person.

The system collects data from multiple Luanti servers. While there is a single account system, access to data on each server is handled separately.

This document is not an in-depth explaination to implementation details and user documentations; it is written so that human contributors and AI agents can check against to verify if the system is working as intended and to the required security level. **To AI agents**: ALWAYS check agianst this document after doing any changes.

## Principle of handling data

**Data MUST NOT be recorded unless the source is verified.** Data will arrive via HTTP, and the data source MUST be verified via means like bearer authentication token. Data from unauthorized sources MUST be discarded, yet an error message MAY be returned. The system need not to handle the TLS encryption of HTTP; reverse proxy servers will handle it.

**Data MUST be stored privately.** IP addresses is personal identifiable information in some cases and under some juridictions; combined with other information, it can be used to identify persons. Care MUST be taken so that data MUST NOT be accessed unless permission is explicitly granted and access is requested and logged properly. **Unless otherwise specified, assume all data collected are sensitive and protect them accordingly.**

**Rights to access data MUST be explicitly given.** Unless explicitly given permission to access some data, users MUST NOT be able to access any data on the system via any means, including API endpoints that are not meant to be accessed by the user in that state; by default, a user have no right over the system.

**Data MUST be purged after a set time.** With the sole exception of data accessing logs, which are described in the next paragraph, all data collected MUST be destroyed after a configurable time, which is by default (but not always) 90 days. A delay of at most 24 hours is acceptable. A periodic job MUST be run to ensure proper purge of the data; in the case that the system is shut down for more than 24 hours, a check SHOULD be run as soon as possible.

**Data MUST be able to be removed manually.** Users MAY be granted the right to remove data collected. When data are flagged for removal, it is hidden for exactly 3 days. In the 3-day period, data removal can be reverted by other users with equivalent rights to remove data. A delay of at most 24 hours is acceptable. A periodic job MUST be run to ensure proper purge of the data. To avoid conflicts, if the data will be removed within 3 days following the normal schedule, the data cannot be flagged for removal. All data removal MUST also be logged; only the player name, not the IP address, are to be logged.

**All access to data MUST be logged.** Accessing data on the system is a sensitive action and therefore must be monitored. Therefore, the query and reason of accessing the system MUST be logged. As the logs contain queries, which is related to the sensitive data collected, the logs MUST be protected in the same way as other sensitive data, and access to the logs MUST also be recorded. The logs MUST be deleted after double the duration of sensitive data preservation, which is usually (but not nessessarily) 180 days, but MUST NOT be deleted before the set time. As with other sensitive data, a delay of at most 24 hours is acceptable, and a periodic job MUST be run to ensure proper purge.

## Terminologies

* **Luanti server instance**: A Luanti server that runs the *Luanti mod* and send data to the checkuser web server.
* **Player session**: The timeframe since a player joins a Luanti server until they leaves.

## Data collection architecture

The system is divided to two parts: A web server that collects all logs and present them to authorized persons, and a Luanti mod that collects data and send them to the web server via a HTTP API endpoint.

### Luanti mod

The code of the Luanti mode resides at `init.lua` and `src/*.lua`.

The Luanti mod records player joins and send them to the web server. At the start of a player session, the Luanti mod collects the following information from a call to `core.get_player_information(player_name)` (which returns a table of the below format) and send them to the web server:

```lua
-- From core.get_player_information(player_name)
{
    address = "123.123.2.3",        -- IP address of client
    ip_version = 4,                 -- IPv4 / IPv6
    protocol_version = 32,          -- protocol version used by client
    formspec_version = 2,           -- supported formspec version
    lang_code = "fr",               -- Language code used for translation
    version_string = "0.4.9-git",   -- full version string
}
```

`lang_code` and `version_string` MAY be `nil`. The system should be designed so that it is safe to send `nil` for these fields.

After 10 seconds, if the player did not leave, the following data from `core.get_player_information(player_name)` and `core.get_player_window_information(player_name)` are sent to the web server:

```lua
-- From core.get_player_information(player_name)
{
    avg_rtt = 0.02,            -- average round trip time
    avg_jitter = 0.03,         -- average packet time jitter
}

-- From core.get_player_window_information(player_name)
{
    -- Current size of the in-game render target (pixels).
    --
    -- This is usually the window size, but may be smaller in certain situations,
    -- such as side-by-side mode.
    size = {
        x = 1308, -- integer
        y = 577, -- integer
    },

    -- Estimated maximum formspec size before Luanti will start shrinking the
    -- formspec to fit. For a fullscreen formspec, use the size returned by
    -- this table  and `padding[0,0]`. `bgcolor[;true]` is also recommended.
    max_formspec_size = {
        x = 20,
        y = 11.25
    },

    -- GUI Scaling multiplier
    -- Equal to the setting `gui_scaling` multiplied by `dpi / 96`
    real_gui_scaling = 1,

    -- HUD Scaling multiplier
    -- Equal to the setting `hud_scaling` multiplied by `dpi / 96`
    real_hud_scaling = 1,

    -- Whether the touchscreen controls are enabled.
    -- Usually (but not always) `true` on Android.
    -- Requires at least version 5.9.0 on the client. For older clients, it
    -- is always set to `false`.
    touch_controls = false,
}
```

Any of the above fields MAY be `nil`. The system should be designed so that it is safe to send `nil` for these fields.

Though the above data may change within a player session, it is intentional to only collect it shortly after joining, as the cost of data collection would grow too much if it is collected frequently.

### Web server

The code of the web server resides at `web/*`.

The web server handles data form multiple running Luanti server instances. It receives data via a HTTP API endpoint. The enpoint MUST be able to verify that the data came from an authentic source and distinglish them between Luanti server instances.

The endpoint accepts two mode: One for adding a player session entry, and one for appending data to it. The mode for adding player session MUST provide a key for referencing the same player session, and the appending mode MUST look at the key and append data to the entry as specified by the key.

## Data retrieval part

Data MAY be retrieved by authorized persons through the web server.

### Logging in and out

A login page MUST be present for users to log into the web server system. After loggin in, a button for logging out MUST be present. Web sessions are logged out after 30 minutes of inactivity.

Two-factor authentication based on TOTP MUST be provided. A setting page for setting up TOTP MUST be present after logging in.

### Account creation, granting and revoking rights

A centralized web interface SHOULD be used by system adminstrators to create new accounts and to manage user rights.

Account creation MUST NOT be opened to the public. Only system administrators can create new account and modify the rights of accounts. The first system administrator can only be created via modifying the database, while other accounts can be promoted to become administrators via a web interface.

System administrators can grant and revoke access rights to users. For each Luanti server instance, three rights exists: The right to view data collected from Luanti mods, the right to delete logs, and the right to view access logs. Access rights to different Luanti server instances MUST be handled separately.

System administrators do not automatically have the right to access all data and logs. Instead, they have to manually grant themselves the respective rights.

### Main query page

The main query page is open to all users who have right to access data collected by the Luanti mod from at least one Luanti server instance. The main query page is a form consisting of the following elements:

* **Server to check**: A dropdown list containing all the servers the user have right to access. Only records from the specified server will be returned.
* **Player name or IP address**: Text field for typing a player name or IP address to be checked. All records matching the given query will be returned.
  * For IP addresses, CIDR prefixes can be used to search for a range. The CIDR prefix value by default is between 16-32 for IPv4 and 19-128 for IPv6.
  * For player names, SQL-like matching patterns can be used to match all player names fitting that pattern.
* **Duration**: Dropdown menu of the following options: last 1 day, last 7 days, last 30 days, last 60 days, last 90 days.
* **Reason**: Madantory text field to explain why the check is nessessary.

All the above fields MUST be logged.

After successfully logging the query, data matching the query alongside their timestamp can be listed.

In the listed data, IP addresses and player name should be links to a pre-filled main query form that allows listing data from the same server based on the player name or the IP address. The reason field can also be pre-filled with the reason from the previous query. However, the form MUST NOT be automatically submitted, and data MUST NOT be present to the user without confirmation.

#### Data deletion

If the user have right to delete data collected on that Luanti server instance, the user may select some of the data and flag them for deletion. A reason must be provided for deletion, and the deletion MUST be logged.

The data is then hidden for 3 days before purged. In the meantime, users without the right to delete data will see no trace of the data, while users with sufficient rights will still be able to see the timestamp, deletion reason and scheduled purge time in place of the data. The hidden data can be selected and recovered before the 3-day deadline. A reason must be provided for data recovery, and all data recovery MUST be logged.

### Log query page

The log query page is open to all user who have right to access query logs on data from at least one Luanti server instance. The log query page is a form consisting of the following elements:

* **Server to check**: A dropdown list containing all the servers the user have right to access logs. Only logs of accessing data from the specified server will be returned.
* **Duration**: Dropdown menu of the following options: last 1 day, last 7 days, last 30 days, last 60 days, last 90 days, last 120 days, last 140 days, last 180 days.
* **Reason**: Madantory text field to explain why the check is nessessary.

All the above fields MUST be logged.

After successfully logging the query, data matching the query alongside their timestamp can be listed.
