# /etc/wireguard/wg0.conf
[Interface]
Address    = 10.10.0.2/32
PrivateKey = <CLIENT_PRIVATE_KEY>
DNS        = 10.10.0.1

[Peer]
PublicKey  = <SERVER_PUBLIC_KEY>
Endpoint   = <SERVER_FQDN_OR_IP>:51820
AllowedIPs = 10.10.0.0/24
PersistentKeepalive = 25


sudo wg-quick up wg0
sudo wg show
ip route get <TARGET_IP>
curl -I https://<TARGET>/
sudo wg-quick down wg0
