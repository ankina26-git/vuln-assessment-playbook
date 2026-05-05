ssh -f -N -D 1080 \
  -o ExitOnForwardFailure=yes \
  -o ServerAliveInterval=30 \
  -o ServerAliveCountMax=3 \
  user@<VPS_IP>


curl -I --socks5-hostname 127.0.0.1:1080 https://example.com/