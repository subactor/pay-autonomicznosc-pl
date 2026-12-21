# AGENTS.md — subactor/pay-autonomicznosc-pl

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-autonomicznosc-pl`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/autonomicznosc.pl/pay-autonomicznosc-pl-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
