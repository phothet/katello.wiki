Katello Installation

```
[root@katellobox ~]# foreman-installer --scenario katello --foreman-initial-location='Local' --foreman-initial-organization='Home'
Preparing installation Done
  Success!
  * Katello is running at https://katellobox.domain.local
      Initial credentials are admin / <password>
  * To install an additional Foreman proxy on separate machine continue by running:

      foreman-proxy-certs-generate --foreman-proxy-fqdn "$FOREMAN_PROXY" --certs-tar "/root/$FOREMAN_PROXY-certs.tar"
  The full log is at /var/log/foreman-installer/katello.log
```
Proxy Install

```
foreman-proxy-certs-generate --foreman-proxy-fqdn "$FOREMAN_PROXY" --certs-tar "/root/$FOREMAN_PROXY-certs.tar"
```
