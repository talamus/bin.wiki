```bash
#!/bin/bash
cd "$(dirname "$0")"
LOG_FILE="$0.log"

function log { IFS=$'\t'; printf "$(date -Iseconds)\t$*\n" | tee -a "$LOG_FILE"; }
function INFO { log '[INFO]' "$@"; }
function WARNING { log '[WARNING]' "$@"; }
function ERROR { log '[ERROR]' "$@"; exit 1; }

which curl > /dev/null                                         || ERROR CURL "`curl` not installed"
curl -sO https://nimbus.fi/images/desert.jpg                   || ERROR CURL "Background image not found."

INFO "All Ok."
```