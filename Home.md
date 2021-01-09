Welcome to the Protection-against-IpSpoofing wiki!

# What is IP spoofing?

According to Wikipedia,IP address spoofing or IP spoofing is the creation of Internet Protocol packets with a false source IP address, for the purpose of impersonating another computing system.

Let's say you are the *Attacker(A)*, and your real IP address is `1.1.1.1`, and you want to attack the *Victim(V)*, and her IP address is `2.2.2.2`. In order to conceal your identity, your spoof your actual IP I.e. `1.1.1.1` to let's say `5.5.5.5`, and launch an attack against *Victim(V)*! By this way, you can use your spoofed IP address(5.5.5.5), pretending as someone else!

Nowadays there are many systems which implement protection against IP spoofing attacks. The simple way to do that on your server is as follows.

1. Navigate to your `hosts.conf` by typing `nano /etc/hosts.conf` on your terminal.

2. Comment out(or delete) the defalut contents on `hosts.conf`, and add `
         order bind hosts
         nospoof on
        `
You can also write your custom scripts with extra security, it depends on your priorities and expertise.

