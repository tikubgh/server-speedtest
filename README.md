VPS server speedtest checker

## 🚀 Installation: Speedtest - Debian 13

- sudo apt-get install curl && curl -s https://packagecloud.io/install/repositories/ookla/speedtest-cli/script.deb.sh | sudo bash
- sudo apt-get install speedtest
- speedtest --accept-license --accept-gdpr
- speedtest
  
- Single line command: sudo apt-get install -y curl && curl -s https://packagecloud.io/install/repositories/ookla/speedtest-cli/script.deb.sh | sudo bash && sudo apt-get install -y speedtest && speedtest --accept-license --accept-gdpr

Alternative loop Python version
- sudo apt update && sudo apt install speedtest-cli -y
- while true; do speedtest; sleep 5; done


## 🚀 Installation: Fast - Debian 13

- sudo snap install fast && fast || { sudo apt-get update && sudo apt-get install -y nodejs npm && sudo npm install -g fast-cli && fast; }
- fast

## VPS server details :
- curl -sL yabs.sh | bash
- curl -Lso- bench.sh | bash
- curl -sL nws.sh | bash
- curl -s wget.racing/nench.sh | bash
- curl -sL bench.laset.com | bash
- wget -qO- https://raw.githubusercontent.com/LemonBench/LemonBench/main/LemonBench.sh | bash -s -- --fast
- curl -Lso- https://mirrors.viethosting.com/scripts/vh-benchmark.sh | bash
- wget -qO- https://raw.githubusercontent.com/mgutz/vpsbench/master/vpsbench | bash
- curl -sL https://raw.githubusercontent.com/cash602-cmd/vps-bench/main/bench.sh | bash
- bash <(curl -fsSL https://hosterguide.com/bench.sh)
- bash <(curl -L -s check.unlock.media) 


## ip address:
curl -4 ifconfig.me
