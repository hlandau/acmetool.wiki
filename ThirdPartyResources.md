This is a list of things people have made for working with acmetool. Feel free to amend this list. The author cannot vouch for the safety of anything listed here.

## Tutorials

- <strike>[Using acmetool to secure GitLab](https://tehscorpion.github.io/2016/04/06/using-acmetool-to-secure-gitlab/)</strike>

## DNS hook scripts

Use of DNS challenges requires that you provision a hook script which can
install and remove DNS challenge values. The following hook scripts are
available:

- [dns.hook](https://github.com/hlandau/acmetool/blob/master/_doc/contrib/dns.hook) (official, maintained here) — a hook script using    nsupdate (DNS UPDATE)
- [dns.hook for Knot](https://github.com/hlandau/acmetool/issues/161) — third party modification of dns.hook to support the Knot DNS server
- [Cloudflare hook](https://github.com/yinguanhao/acme-dns-hook-cloudflare) (unofficial, Python 3) — third party hook by     yinguanhao
- [OVH DNS hook](https://github.com/hlandau/acmetool/blob/master/_doc/contrib/ovh.hook) — third party hook contributed by asquelt
- [acmetool_multidns_hooks](https://github.com/md2k/acmetool_multidns_hooks) — advanced third party DNS hooks for CloudFlare and Amazon Route53

You can [implement your own hook](https://github.com/hlandau/acmetool/blob/master/_doc/SCHEMA.md#challenge-dns-start-challenge-dns-stop).

## TLS-SNI hook scripts (deprecated)

- [tls-hook.sh](https://gist.github.com/hdonnay/1b1930dd91c42935a44c18781c38455f) -- A hook script using nginx.

## Certificate Transparency hooks

acmetool does not currently support retrieving Certificate Transparency Signed
Certificate Timestamps (SCT) for the purposes of webserver SCT stapling ([bug #3](https://github.com/hlandau/acmetool/issues/3)). However, it is possible to use
third-party utilities to rig this into place. [One such user-contributed script
can be found
here.](https://github.com/hlandau/acmetool/issues/3#issuecomment-234723530).

## Systemd Integration

- [gist by Thermi](https://gist.github.com/Thermi/05f2a2903dee6c37bbbb31405ee082d2) demonstrating how systemd's service and timer files can be used to integrate acmetool into a system. The files are highly system-specific, but could be easily adapted.