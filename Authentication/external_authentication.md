External Authentication Systems in _leihs_
===========================================

## _External Authentication Systems_ in _leihs_

An external authentication system consists of an **HTTP service** and a
corresponding **configuration in _leihs_**. The role of the external service is to
assert that a user who desires to sign in to _leihs_ is who they claim to
be and forward this assertion to _leihs_. 

![Diagram External Authentication](./Authentication/external_authentication.svg)

### The Flow of Data during a Sign-in Process as an Example

The following steps are carried out during a successful sign in process when
using an _external authentication system_. 

1. A currently not signed in user provides their identity (either in the
   form of the `email`, `login`, or `org_id`) and requests to sign in via the
   _leihs_ UI.

2. Leihs evaluates this request and offers available authentication methods 
  for the particular user. 

3. The user proceeds for example with an external authentication system.

4. _leihs_ prepares an _authentication token_ and forwards the user to the 
  external service via an HTTP redirect (sending the token via URL parameters).  

5. The external authentication system will (in general first) _verify origin_
   and _validity_ of the token. 
   
6. The external service performs authentication of the user.

7. The external service creates a further token which proves successful
   authentication and redirects the user back to _leihs_. 

8. _leihs_ will _verify origin_ and _validity_ of the token and creates a
   session for the user.

The procedure stated above is the most general case. _leihs_ can shortcut steps
and follow simpler procedures in some cases: if exactly one external
authentication system is available for a user and password sign-in is disabled,
the user is redirected to it directly. 


### Some Key Properties of External Authentication in _leihs_

* An external authentication system is bound to leihs with a public/private key
  pair (PKI) and via an URL. 

* For every external systems there is also a **public/private key pair** in _leihs_.  

* This allows the external authentication system to be controlled and run 
  independently of leihs. This setup (and the communication based purely 
  on redirects) **tolerates firewalls**. 

* The tokens sent forth and back to leihs follow the [JWT](https://jwt.io/)
  standard.

* Leihs supports only `ES256` keys, see also [External
  Authentication Keys](./external_authentication_keys).

* Users are **associated directly** or via **groups** to authentication systems in
  _leihs._ 

* If several authentication systems are available, they are offered ordered by
  their priority (highest first).



### Configuration within a _leihs_ Instance

Authentication systems can be managed via the admin UI. Creating, updating and
deleting authentication systems requires the role of an _leihs system
administrator_.  Adding users and groups to an authentication system requires
the role of a _leihs administrator_.

The keys of an authentication system:

* **Internal private/public key:** the key pair of leihs for this system. leihs
  signs its tokens with the private key; the external service needs the
  internal public key to verify them.
* **External public key:** the public key of the external service. leihs
  verifies the tokens of the external service with it.

See also [Roles](Roles) and [External Authentication Keys](./external_authentication_keys).
  

### Protocol

#### Sign-in request

leihs redirects the user to `<external_sign_in_url>?token=<token>`. The token is
signed with the internal private key (`ES256`), is valid for 90 seconds and
contains the claims:

* `email`, `login`, `org_id`: each only if enabled in the configuration of the
  authentication system ("Send email-address", "Send login", "Send org_id"),
* `server_base_url`: the `external_base_url` of leihs,
* `return_to`: where to go after the sign-in (optional),
* `path`: the path of the sign-in callback, i.e.
  `/sign-in/external-authentication/<authentication-system-id>/sign-in`,
* `iat`, `exp`.

#### Sign-in response

After a successful authentication the external service calls
`<server_base_url><path>?token=<token>`, either by redirecting the user (`GET`,
leihs responds with a redirect and sets the session cookie) or directly (`POST`,
leihs responds with `200`). The token must be signed with the private key of the
external service (`ES256`) and contain:

* `sign_in_request_token`: the token received from leihs,
* `success`: `true`, or `false` together with an `error_message`,
* at least one of `email`, `login` or `org_id` identifying the user,
* `external_session_id` (optional): used for single sign-out.

#### Sign-up

If an authentication system has a "Sign-up email address match" (a case-insensitive
regular expression), it is also offered to users who enter an unknown e-mail
address matching it. Creating the user in leihs is up to the external service
(see [Admin-API](Admin-API)).

#### Sign-out

If an "External sign-out URL" is configured, leihs redirects the user there on
sign-out with a token containing `back_to`, `email` and `external_session_id`.

The external service can also end leihs sessions itself by calling
`/sign-out/external-authentication/<authentication-system-id>/sso-sign-out?token=<token>`
with a token containing the `external_session_id`. leihs deletes the matching
sessions and responds with `204`.

### Caveats 

* The sign-in process via an external or internal authentication system in
  leihs **does not create or update properties of a user**.
  
  The _leihs-admin_ service features an API to manage users and groups which
  should be used for this purpose.  It is possible (however not recommended) to
  combine these two functionalities in the same service.


### Implementations of Authentication-System Services 

The following implementations can be used as examples or starting points for own implementations.

* [Microsoft Entra ID (formerly Azure Active Directory) - leihs Authentication System](https://github.com/leihs/azure-active-directory-leihs-authentication-system)

  This authentication system uses the [OpenID Connect](https://en.wikipedia.org/wiki/OpenID_Connect) 
  feature of Microsoft Entra ID.

* [ZHdK Switch-AAI Shibboleth leihs Authentication-System](https://github.com/leihs/leihs-zhdk-switchaai-shibboleth-auth-system) (archived)

  [Switch-AAI](https://www.switch.ch/aai/) is a federated  "Authentication and Authorization Infrastructure" provided by Switch.
  Technology wise it is based on [**Shibboleth**](https://www.shibboleth.net/).

* [ZHdK AGW leihs Authentication-System](https://github.com/leihs/leihs-zhdk-agw-auth-system)

  AGW is the name of the internal authentication system at the ZHdK. The sign in process used by AGW
  is very similar to the one used by [**OAuth**](https://oauth.net/).

