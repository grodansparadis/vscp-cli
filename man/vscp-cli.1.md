% VSCP-CLI(1) VSCP command line tools
% Åke Hedman, Grodans Paradis AB
% December 2026

# NAME

vscp-cli - VSCP command line tools

# SYNOPSIS

*tool* [*connection options*] [*options*] [*arguments*]

where *tool* is one of **vscp-send**, **vscp-dump**, **vscp-gen**,
**vscp-reg**, **vscp-info**, **vscp-scan**, **vscp-stream**,
**vscp-diagnostic**, **vscp-error** or **vscp-log**.

# DESCRIPTION

The VSCP command line tools send, dump and generate VSCP events, read and
write the registers of nodes, fetch the GUID and MDF of nodes, find the
nodes on a segment and collect stream data, diagnostics, errors and log
messages from nodes. They work over every VSCP transport: tcp/ip, UDP,
multicast, websockets (ws1/ws2), MQTT, SocketCAN (Linux), CANAL drivers and
Level II drivers. TLS, AES encryption and HMAC authentication are used where
the transport has them.

There is no **vscp-cli** program. This page gives an overview; each tool has
a man page of its own with all its options.

# TOOLS

**vscp-send**(1)
:   Send events, from the command line or replayed from a file.

**vscp-dump**(1)
:   Show received events as text, VSCP string, JSON, XML or CSV.

**vscp-gen**(1)
:   Generate random, fixed or counting events for testing.

**vscp-reg**(1)
:   Read, write and dump the registers of a node.

**vscp-info**(1)
:   Show the GUID, MDF URL, firmware version and more of a node; download
    and show its MDF.

**vscp-scan**(1)
:   Find the nodes on a segment.

**vscp-stream**(1)
:   Collect Stream Data as text or hexadecimal bytes.

**vscp-diagnostic**(1)
:   Show readable node diagnostics.

**vscp-error**(1)
:   Show readable node errors.

**vscp-log**(1)
:   Assemble node log messages with channel IDs and severity.

# COMMON OPTIONS

All tools share the connection and security options. The most used are:

**-i**, **\-\-interface** *TYPE*
:   **tcpip**, **udp**, **multicast**, **ws1**, **ws2**, **mqtt**,
    **socketcan** (Linux), **canal** or **level2**.

**-H**, **\-\-host** *HOST*, **-P**, **\-\-port** *PORT*
:   Server, broker, destination address (udp) or multicast group, and port.

**-u**, **\-\-user** *USER*, **\-\-password** *PASSWORD*
:   User name and password. Prefer the **VSCP_PASSWORD** environment
    variable for the password.

**-c**, **\-\-config** *FILE*
:   JSON file with the interface's settings and stored arguments: **args**
    for all tools and an array per tool (for example **vscp-send**). The
    command line overrides them.

**\-\-tls**, **-e**, **\-\-encryption** *ALG*
:   TLS, and AES encryption (**aes128**, **aes192**, **aes256**).

**-v**, **\-\-verbose**
:   Log output on standard error, repeat for more (**-vv**).

**-h**, **\-\-help**, **\-\-version**
:   Show the options or the version of a tool.

The man page of each tool lists all of them.

# ENVIRONMENT

**VSCP_PASSWORD**, **VSCP_KEY**, **VSCP_HMAC_KEY**
:   Password, AES key and HMAC key when not given on the command line.

# FILES

*/usr/share/vscp-cli/examples/*
:   Example configuration files for every interface (*tcpip-tls-encrypted.json*,
    *mqtt-tls.json*, *socketcan.json*, ...), a configuration with stored
    arguments (*profile.json*) and events to replay with **vscp-send**
    (*events.txt*).

# EXIT STATUS

**0** OK. **1** the operation failed. **2** command line or settings error.
**3** no connection. **4** no answer, no node found or too few events. See
the man page of each tool for details.

# EXAMPLES

    vscp-dump -i socketcan --device can0

    vscp-send -i socketcan --device can0 30 5 0 1 2

    vscp-info -i tcpip -H server -N 7 --mdf

    vscp-log -i tcpip -H server --from -:07 -l node7.log

    vscp-dump -c /usr/share/vscp-cli/examples/profile.json

# SEE ALSO

**vscp-send**(1), **vscp-dump**(1), **vscp-gen**(1), **vscp-reg**(1),
**vscp-info**(1), **vscp-scan**(1), **vscp-stream**(1),
**vscp-diagnostic**(1), **vscp-error**(1), **vscp-log**(1), **vscpd**(8)

The full documentation: <https://github.com/grodansparadis/vscp-cli/tree/main/docs>

The VSCP specification: <https://grodansparadis.github.io/vscp-doc-spec>
