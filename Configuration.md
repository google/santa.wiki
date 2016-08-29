Client Configuration
====================

Santa can be configured using a Property List file stored at /var/db/santa/config.plist.

This file should always be owned by root:wheel with permissions set to 0600. Many keys are protected and cannot be changed while santad is running if a sync server is configured.


### ClientMode

Without specifying a `ClientMode` key in `/var/db/santa/config.plist`, or setting it to the integer value `1`, Santa operates in the default MONITOR mode, during which blacklisting actions can be performed.

If the key is set to `2`, `LOCKDOWN` mode blocks any execution of binaries that are not whitelisted by either hash (fingerprint of the entire binary itself), SHA-256 fingerprint of the certificate used to sign the binary (if present), or path on the filesystem via a [WhitelistRegex](https://github.com/google/santa/wiki/Configuration#WhitelistRegex_BlacklistRegex) entry.


### WhitelistRegex/BlacklistRegex

Entering a valid regex in the WhitelistRegex or BlacklistRegex key specifies a matching path on the filesystem to evaluate accordingly. This currently uses the NSRegularExpression/ICU standard implementation, which includes the capability to perform a 'negative lookahead' - you can therefore first exclude any non-applicable paths before specifying the ones you would like to include rules for, instead of needing to use both white and blacklisting in pairs for complex nesting. The BlacklistRegex is matched first.

The regex must always include a ^ to anchor matches at the beginning of the path. If the configured regex does not
include a ^ at the beginning, it will be prepended.

```
sudo defaults write /var/db/santa/config.plist BlacklistRegex "'^(?:/Users)/.*'"
```

### FileChangesRegex

While not enabled by default, an analog to File Integrity Monitoring can be performed by providing a regular expression to keep track of changes to paths that match the regex. It is important to be wary of using a 'greedy' regex, which could have performance implications. One possible use case is to track pidfiles, or exact config files like `/etc/hosts` and `/etc/sudoers` to enable real-time modification monitoring.

Take into account the fact your logging configuration (as outlined below) will need to cope with the increased quantity of logs.

### EnablePageZeroProtection

This boolean key is enabled by default and is only applicable in the event that a 32-bit executable is launched that lacks a __PAGEZERO segment, as described [here](https://www.blackhat.com/docs/eu-15/materials/eu-15-Todesco-Attacking-The-XNU-Kernal-In-El-Capitain.pdf). Some legitimate applications may not have this set, in which case you should work with the developer/vendor.

Customizing the GUI
===================

The following keys allow you to customize the messages displayed and labels on buttons in the Santa GUI interface. Defaults are provided, but you may want to direct customers or end users to the helpdesk for the ~BlockMessage keys, and/or a MoreInfo webpage with documentation. This would be in addition to training on when and why they would see Santa in action.

* MoreInfoURL
* EventDetailURL
* EventDetailBundleURL
* EventDetailText
* UnknownBlockMessage
* BannedBlockMessage
* ModeNotificationMonitor
* ModeNotificationLockdown


## Keys to be used with a TLS server

### SyncBaseURL

When configured, `SyncBaseURL` _**prevents santactl from adding or modifying rules on the local machine**_. The key should be set to a string containing a URL for a synchronization server. This one endpoint is where both the events stored in the database are uploaded to, and rules are synced down from. One currently supported public server implementation is the [Zentral](https://github.com/zentralopensource) project, but as Santa is not yet 1.0, care should be exercised to make sure deployed versions are tested thoroughly.

The following keys are used with a sync server to secure its communication, perform basic identification (for cross-correlating in inventory) and authenticate the client.

* ServerAuthRootsData - expects valid PEM data containing one or more certificates, which therefore overrides the trusted CA's that ship with the OS
* ServerAuthRootsFile - instead of the previous PEM data this can be a file on disk containing the same data
* ClientAuthCertificateFile - path to a PKCS#12 file
* ClientAuthCertificatePassword - password for the previous value
* ClientAuthCertificateCN - the Common Name of a certificate in the System keychain to be used for sync authentication. The corresponding private key must also be in the keychain.
* ClientAuthCertificateIssuerCN - the Issuer Name of a certificate in the System keychain to be used for sync authentication. The corresponding private key must also be in the keychain.
* MachineOwner - may be used to designate the primary users name as a string value
* MachineID - if not set, hardware UUID is used
* MachineOwnerPlist - instead of setting this in `/var/db/santa/config.plist` directly, it can be loaded from an external file at the given path
* MachineOwnerKey - when paired with MachineOwnerPlist, this designates what key to derive this value from
* MachineIDPlist - as above with MachineOwnerPlist, the path to a plist containing the appropriate value
* MachineIDKey - as above, what key to derive this value from


# Logging Configuration

The release Santa install includes an [Apple System Log](https://developer.apple.com/legacy/library/documentation/Darwin/Reference/ManPages/man5/asl.conf.5.html) configuration [file](https://github.com/google/santa/blob/master/Conf/com.google.santa.asl.conf) to track any binary launch actions. This will almost certainly not be adequate for environments that do not currently have log aggregation and/or have particularly 'chatty' binaries (we're referring to those that either respawn on a frequent schedule and/or 'shell out' to perform its duties).

Consider 'muting' entries that do not provide helpful information (e.g. GitHub Desktop) by putting 'skip' entries above the current [line 5](https://github.com/google/santa/blob/master/Conf/com.google.santa.asl.conf#L5),
`? [= Facility com.google.santa] claim`. Here is a sample:

```
? [= Sender kernel] [S= Message santa-driver:] file /var/log/santa.log
? [= Facility com.google.santa] [S= Message path=/Applications/GitHub.app/Contents/Frameworks/Squirrel.framework/Versions/A/Resources/ShipIt] skip
? [= Facility com.google.santa] claim
```

Once you've changed the file, you'll need to tell syslogd to re-read the config:

```sudo killall -HUP syslogd```

See also [FileChangesRegex](https://github.com/google/santa/wiki/Configuration#FileChangesRegex) above for additional considerations.
