# UnrealIRCD Modules

A collection of third-party C modules for UnrealIRCd 6, maintained for AlbaChat.

> **Status:** These modules are source examples and may require adjustment for your UnrealIRCd version, build environment, API, and configuration conventions. Review and test all code before deploying it on a production network.

## Module index

| Module | Description | Key requirements |
| --- | --- | --- |
| [`banVPN.c`](banVPN.c) | Intended to check connecting users through IPQualityScore and disconnect addresses reported as VPNs. | libcurl, an API key, and a response buffer implementation. The current source uses an incomplete pseudo-response check and should not be considered production-ready. |
| [`citywhois.c`](citywhois.c) | Adds an English city name to `/WHOIS` output shown to IRC operators. It loads a MaxMind-compatible GeoIP database and looks up the user's IP address. | libmaxminddb and a readable `.mmdb` database file. |

## `citywhois.c`

`citywhois.c` registers a global UnrealIRCd 6 module named `third/citywhois` and hooks UnrealIRCd's configuration and WHOIS processing.

Configure the database in `unrealircd.conf` with:

```unrealircd
citywhois {
    db "/absolute/path/to/GeoLite2-City.mmdb";
}
```

The module:

- validates that the database path is readable during configuration testing;
- opens the database with memory-mapped I/O during configuration processing;
- closes and frees the database cleanly during module unload or reconfiguration;
- adds `:is connecting from City: <city>` to WHOIS output for IRC operators;
- reports `City unknown` when no city entry is available.

Only users accepted by `IsOper(requester)` receive the city information. The lookup uses `acptr->ip`, so proxy, gateway, and cloaked-address behavior depends on the IRCd configuration and the IP database used.

## `banVPN.c`

`banVPN.c` is a VPN-detection example that uses libcurl to query an external IP reputation API while a user connects. The intended flow is:

1. obtain the connecting user's IP;
2. send an HTTPS request to the API;
3. inspect the JSON response for a VPN result;
4. notify and kill the user when a VPN is detected.

The repository's README is an older generic example and may not match the current UnrealIRCd API. Before compiling this module, the source must be completed and corrected:

- replace `YOUR_API_KEY` with a properly configured secret;
- add a response write callback and storage buffer, because `response` is not defined in the shown source;
- parse JSON with a real JSON parser or a response contract you control;
- adapt the old `User`/`hook_add_ref` APIs to the UnrealIRCd 6 module API used in `citywhois.c`;
- replace the direct connection hook and kill path with the supported UnrealIRCd 6 lifecycle and rejection mechanism;
- decide whether false positives should warn, GLINE, KLINE, or reject registration, and document that policy.

External HTTP requests are synchronous and add latency to connection handling. API quotas, outages, privacy obligations, and false positives should be considered before deployment.

## Build and install

These modules use UnrealIRCd's native module build process. Use the UnrealIRCd 6 source tree and toolchain that matches the server you run.

Typical compilation steps are:

```bash
cd /path/to/unrealircd
./Config
make
```

Copy or link source modules into UnrealIRCd's third-party module build location according to the UnrealIRCd 6 documentation, then compile the module with the IRCd build tooling rather than using an ad-hoc `gcc` command. A module loaded on a server must use the same UnrealIRCd headers and ABI as that server.

After a successful build, load modules in `unrealircd.conf` using UnrealIRCd 6 syntax, for example:

```unrealircd
loadmodule "third/citywhois";
```

Then rehash or restart the IRCd and inspect its startup/configuration logs.

## Dependencies

- UnrealIRCd 6 build headers and build tooling;
- a C compiler and matching development environment;
- libmaxminddb for `citywhois.c`;
- libcurl for `banVPN.c`;
- a VPN-detection API account if `banVPN.c` is completed and deployed;
- a MaxMind/GeoLite2 City database if `citywhois.c` is used.

## Security and privacy

- Do not commit API keys or database-provider credentials.
- Restrict access to configuration files and database paths.
- GeoIP location output is an approximation and is not proof of a user's physical identity.
- VPN detection APIs can produce false positives and false negatives; test against known networks before applying bans.
- External requests disclose IPs to the provider unless use is expressly covered by your network policy.
- Use logs and moderation actions responsibly, and follow applicable privacy and retention rules.

## Compatibility

The repository targets UnrealIRCd 6, but its modules are not equally complete. `citywhois.c` follows UnrealIRCd 6 module patterns. `banVPN.c` contains legacy or illustrative code and requires an API implementation and UnrealIRCd 6 API review before it can be trusted in production.

## Contributing

When reporting a problem, include:

- the module name and source revision;
- UnrealIRCd version and build platform;
- relevant configuration with secrets removed;
- startup and rehash logs;
- exact behavior and reproduction steps.

## License

No license file is currently listed in this repository. Obtain permission from the repository maintainers before redistributing or deploying these modules.

## Repository

[albachat/UnrealIRCD-modules](https://github.com/albachat/UnrealIRCD-modules) · UnrealIRCd 6 modules maintained by AlbaChat.
