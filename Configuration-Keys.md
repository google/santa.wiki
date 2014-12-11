Santa can be configured using a Property List file stored at /var/db/santa/config.plist.

This file should always be owned by root:wheel with permissions set to 0600.

# Basic Keys

### ClientMode

`ClientMode` is an integer. Set to `1` the client is in `MONITOR` mode. Set to `2` the client is in `LOCKDOWN` mode.

In `MONITOR` mode the client will only block binaries that are in the database as Deny. Any binary that is unknown will be allowed.

In `LOCKDOWN` mode the client will deny any binary that does not have an Allow rule (either for the binary or the code-signing certificate).

### DebugLogging

If `DebugLogging` is set to `True`, debug logging will be enabled in `santad` and `santactl`. This does not affect `santa-driver`.

Debug logging is generally not useful unless you're having trouble.

# Sync Keys

### SyncBaseURL

`SyncBaseURL` should be a string containing a URL for a synchronization server.

### ServerAuthRootsData
### ServerAuthRootsFile

### ClientAuthCertificateCN
### ClientAuthCertificateIssuerCN

### MachineOwner
### MachineID

### MachineOwnerPlist
### MachineOwnerKey

### MachineIDPlist
### MachineIDKey