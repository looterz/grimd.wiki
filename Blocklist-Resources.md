There are many blocklist resources online, and by default grimd is configured to use some of the more popular ones from around the internet for blocking ads and malware domains. Some services exist that will allow you to regularly get blocklist updates automatically from feeds.

## Blocklists

[https://github.com/StevenBlack/hosts/](https://github.com/StevenBlack/hosts/)

## Setting up CriticalStack with grimd

Make an account at [intel.criticalstack.com](https://intel.criticalstack.com/) and follow their setup procedure, and afterwards add ```/opt/criticalstack/``` to the ```sourcedirs``` array in ```grimd.toml```, and restart grimd.