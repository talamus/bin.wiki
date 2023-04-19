```bash
#!/bin/bash
cd "$(dirname "$0")"
LOG_FILE="$(pwd)/$0.log"

function log { IFS=$'\t'; printf "$(date -Iseconds)\t$*\n" | tee -a "$LOG_FILE"; }
function INFO {    echo -ne "\e[97;1m"; log '[INFO]'    "$@"; echo -ne "\e[0m"; }
function WARNING { echo -ne "\e[93;1m"; log '[WARNING]' "$@"; echo -ne "\e[0m"; }
function ERROR {   echo -ne "\e[91;1m"; log '[ERROR]'   "$@"; echo -ne "\e[0m"; exit 1; }

which curl > /dev/null                                         || ERROR CURL "curl not installed"
curl -sO https://nimbus.fi/images/desert.jpg                   || ERROR CURL "Background image not found."

INFO "All Ok."
```