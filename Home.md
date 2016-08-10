Getting Started
===============
Download the latest [release](https://github.com/google/santa/releases) and install it. As a (contrived) example, you can test Santa's functionality by blacklisting the command-line tool 'yes' through running the following command:

```
santactl rule --blacklist --path /usr/bin/yes --message "NO"
```
If you then try to run `yes`, you'll see a window appear saying the application has been blocked from running, with the message 'NO'. That window also enables the end user to mute further notifications for that binary and not cause prompts for 24 hours. The terminal will echo the configured message as well, and you would need to control-c the command to get back to a prompt.

There are two other ways to configure Santa to block (or whitelist) a binary: certificate based (if it is signed), and by filesystem path. It is important to know the way those rules are evaluated and interact, so this simple guide is a way to know what to expect:

When in the default MONITOR mode, first the rules database will be consulted for if there is a blacklist entry for the fingerprint of the binary, which is considered the highest-priority. If there isn't one, it will check the rules for a blacklist entry for the certificate the binary is signed with (if signed). Finally, it will check for a blacklist entry for the path the executable is launched from. At each step, if a whitelist entry exists at a higher-priority level, that will be the rule that is evaluated first to allow the binary to launch.

In LOCKDOWN mode, it follows the same path, but instead looks for a **whitelist** entry, and will only allow the binary to run if an applicable rule is found. 

As a result, you can blacklist all apps by a particular software vendor, but allow one specific 'known-good' version. Or, if you'd like to block executions from a users home folder but still allow those with a signing certificate in the whitelist, that will similarly evaluate to allow a 'safe' app to be launched.

Recommended Deployment
======================  
Before blacklisting or explicitly whitelisting any apps, it is recommended running this for a trial period with all expected apps installed in order to catch autoupdaters, sync processes, and helper apps for thing like video conferencing. In `/var/log/santa.log` you will see certs and binary fingerprints, which you should aggregate with any log collector available to you, with the `cert_sha256` field of the logline being the most useful. Please note the asl.conf may cause the old logs to be purged in a shorter span than you'd need to tell the full extent of apps in use, see [here](https://github.com/google/santa/wiki/Configuration-Keys#asl.conf) for that configuration.

Using a sync server to enable rules to be dynamically customized to individuals or groups is the implementation used at Google, but we hope the tool can be maintainable, as its feature set reaches a 1.0, to support many different use cases. In the meantime, you could use the following steps to distribute certificates of common vendors:

1.  Stop the santad daemon with `sudo launchctl unload /Library/LaunchDaemons/com.google.santad.plist`
2.  Use the `santactl` tool to add `--whitelist --certificate` rules from the cert_sha256 entries logged above, or manually generated with `santactl fileinfo </path/to/binary>` and looking at the first 'SHA-256' entry, Optionally, you can verify it has been applied successfully by running `santactl fileinfo <path/to/app> | grep Rule`. 
3.  _**Only after running sufficient trials to catch all of the software that your org uses!**_ you can restrict launching of apps from all users home folders with the following:

```
sudo defaults write /var/db/santa/config.plist BlacklistRegex "'^(?:/Users)/.*'"
```
_**Unless you like angry phonecalls from coworkers and helpdesk tickets...**_  Please exercise care, and visit [here](https://github.com/google/santa/wiki/Configuration-Keys) for further configuration options