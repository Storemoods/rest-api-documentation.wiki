Should be able to reach the following domains

* Any `storemoods.com` subdomain (`*.storemoods.com`)

Default DNS connectivity

* By default the device uses the [Cloudflare DNS service](https://blog.cloudflare.com/announcing-1111/) (1.1.1.1 and 1.0.0.1)




Requires the following outgoing (internet) ports open.

* TCP/22 (SSH)
* TCP/UDP/53 (DNS)
* TCP/80 (HTTP)
* UDP/123 (NTP)
* TCP/UDP/1883 (MQTT)
* TCP/UDP/8889 (MQTT over TLS - reserved for future use)
* TCP/443 (HTTPS)





For the internal (private) network the device accepts connections to the following ports

* TCP/80 (HTTP)
* TCP/UDP/1883 (MQTT)
* TCP/UDP/8083 (MQTT WebSockets)
* UDP/5353 (MDNS)