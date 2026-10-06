Running through a Reverse Proxy / HTTP Gateway
==============================================

The default deployment of leihs sets up an Apache HTTP Server as reverse proxy
on the deployment target/host. It is possible to run this host in a private
network and route traffic through an additional (upstream) reverse proxy.

The following depicts a simple example of such a setup.

![ZHdK Reverse Proxy Setup](./Reverse-Proxy/ZHdK-Reverse-Proxy.svg)


Setting up a reverse proxy for leihs is mostly straightforward. Note that the
`external_base_url` setting must reflect the public address. For the example of
the ZHdK the proper value is `https://leihs.zhdk.ch`. It is used for redirects,
links in e-mails and the communication with external authentication systems.

The deployment sets `external_base_url` from the Ansible variables
`leihs_external_hostname` and `leihs_external_base_url` (default
`https://{{leihs_external_hostname}}`). Set it in the deployment inventory;
a value changed only in the admin interface is overwritten by the next deploy.

Further relevant variables of the deployment:

* `leihs_virtual_hosts` with `ssl_certificate_file`, `ssl_certificate_key_file`
  and `force_redirect_to_https`,
* `reverse_proxy_custom_ssl_config` for custom SSL settings of the local Apache,
* `restrict_access_via_basic_auth` to protect the instance with HTTP basic
  authentication.

If TLS is terminated at the upstream proxy, check the setting "Sessions Force
Secure" in the admin interface (System & Security settings); it controls the
`Secure` flag of the session cookie.


Switch-AAI Behind an HTTP Reverse Proxy
---------------------------------------

We recommend running a potential Switch-AAI/Shibboleth authentication
adapter, see also [External Authentication Systems in _leihs_](external_authentication),
behind the upstream reverse proxy, but neither on the reverse proxy itself nor
on the machine where leihs is deployed to. This is not a hard requirement but we
found such a setup more flexible and less troublesome.

Some additional configuration on the upstream reverse proxy is needed in order
not to derail the Switch-AAI Apache module (it seems to ignore some of the
additional headers added by the reverse proxy). The configuration values for
the Apache HTTP Server of the upstream proxy read like the following:

        SSLProxyVerify none
        SSLProxyCheckPeerCN off
        SSLProxyCheckPeerName off
        SSLProxyCheckPeerExpire off

Note that these settings disable the verification of the certificate of the
proxied host, including its expiry.

We **recommend running the authentication adapter** (see also [external authentication](external_authentication))
on the **same host where the Shibboleth module is running**. If you diverge
from this setup additional measures must be taken to secure authentication.
