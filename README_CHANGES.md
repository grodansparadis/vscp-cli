# Changes in vscp-cli

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

- Docs: link to the documentation at the top of the README
- vscp library b77097bc: VSCP event dates read from JSON and XML were one month late, and the legacy JSON key `vscpObId` is read
- Man page vscp-cli(1): an overview of all the tools, the options they share, the example files and the exit status. Every tool's man page refers to it, and the install guide tells how to read the man pages

## v261225

- Docs: install with apt from the VSCP apt repository, https://apt.vscp.org
- vscp-stream `-f raw`: writes only the bytes of each stream, to stdout or appended to the `-l` file, for saving a file sent as Stream Data or piping it on.

## v261112 (initial release)

- Name every CI build artifact, archive and checksum file with the version, e.g. `vscp-cli-26.11.12-linux-x86_64.tar.gz`.
- Add CPack packaging: `cpack` builds a Debian package (Linux) and a `.tar.gz` archive; the Linux and Raspberry Pi builds now also publish the `.deb`.
- Add vscp-stream, vscp-diagnostic, vscp-error and vscp-log receivers with optional GUID/nickname filtering, readable output and log files.
- Assemble stream/log fragments with a configurable 500 ms idle timeout and 1 MiB buffer limit; stream output supports text or hexadecimal bytes.
- Render the documentation footer's creation time and software version from its XML variables.
- Fix register-operation timeouts on ARM64.
- Keep the documentation version synchronized with the automatic CLI version updates.
- Accept VSCP GUID formats consistently in GUID options, filters and event strings, JSON and XML.
- vscp-send accepts a standard VSCP event string as a single positional argument.
- vscp-gen can send just measurement events.
- vscp-gen now send valied events.
- Build against the latest vscp master (d75d4f5c6)
- -c/--config can also store arguments: "args" for all tools and an array per tool (for example "vscp-send") with options and the command. The command line overrides them
- Man pages for all six tools, converted from man/<tool>.1.md with pandoc when the tools are built and installed in share/man/man1
- New command line tools, replacing the old vscpcmd code:
  - `vscp-send`: send events given on the command line, as VSCP string/JSON/XML, or from a file.
  - `vscp-dump`: show received events as text, VSCP string, JSON, XML or CSV, with time stamps, filters and a log file.
  - `vscp-gen`: generate random, fixed or counting events (protocol classes are left out unless allowed).
  - `vscp-reg`: read, write and dump node registers; read only registers are reported.
  - `vscp-info`: GUID, MDF URL, firmware version and the other standard registers; download and show the MDF.
  - `vscp-scan`: find nodes with "who is there" or a register read scan.
- All tools work over tcpip, udp, multicast, ws1, ws2, mqtt, socketcan, canal and level2, with TLS, AES-128/192/256 encryption and HMAC-SHA256 authentication where the transport has them. Passwords and keys can come from the environment.
- Builds and tests on Linux x86_64, Raspberry Pi arm64 and armhf, macOS arm64 and Windows x64 in CI, with downloadable artifacts, SHA256SUMS and build badges.
- Documentation in `docs/` (docsify) and example configuration files in `examples/`.
- Version year.month.patch in `src/vscp-cli-version.h`, updated on every push to main.
- Set up structure (dcd2db4)
- Moved vscpcmd to this project from the main project (d70acef)
- Initial commit (ed62db0)

No release has been tagged yet.
