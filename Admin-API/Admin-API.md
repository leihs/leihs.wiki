# Admin-API

The administration interface of _leihs_ is located under the path `/admin/`.


## API

All `/admin/*` routes are also accessible via an API. The front-end
communicates exclusively over this API with the server, so the API can be
explored by inspecting the communication of the web browser with the server.
See also the section "Example Applications" below.

API clients must send the header `Accept: application/json`; otherwise the
HTML page of the front-end is returned.


### Managed Entities and Resources

Most resources under `/admin/`, like `/admin/users/` and `/admin/groups/`, are
part of the API. A few resources, like the inventory exports, are served by
the legacy application and are not designed to be driven automatically.


#### Updating Group Membership

The resource `/admin/groups/:id/users/` used with `PUT` updates all the
members of a group with one single request. This combination is not available
via the front-end but it is very useful for API clients.

A request with the payload e.g.

```
{
   "ids":[ "85cab111-4790-5b83-9c75-343e82037d41",
           "c0777d74-668b-5e01-abb5-f8277baa0ea8"]
}
```

sets the target group to have **exactly** the two users with the respective ids
as members regardless of the membership state before the request. The response
contains the ids of the removed and added users.

Only the key `ids` is accepted; any other key results in an unprocessable
entity 422 response.


### API Token Authentication

API tokens are meant for authenticating automated clients.

An API token is always bound to a user. Access to the various parts of the
application is restricted by the access rights of the user who owns the token.

Tokens are managed in the admin interface on the "API Tokens" tab of a user,
i.e. under `/admin/users/:user-id/api-tokens/`. Admins can manage their own
tokens, System-Admins the tokens of any user.

#### Scopes

Each token has the following scopes:

* `scope_read`, `scope_write`
* `scope_admin_read`, `scope_admin_write`
* `scope_system_admin_read`, `scope_system_admin_write`

Read requests (e.g. `GET`) require only the read scopes, all other requests
also the write scopes. The admin and system-admin scopes only take effect if
the owner of the token is an Admin respectively a System-Admin.

#### Expiry

A token expires after one year by default. Expired tokens are rejected. A
token of a user whose account is disabled is rejected as well.

#### Usage

A token is sent as the HTTP header `Authorization` with the value
`Token ${the_token}`:

```
curl -H "Authorization: Token ${the_token}" \
     -H "Accept: application/json" \
     https://leihs.example.com/admin/groups/
```

Alternatively, HTTP basic authentication can be used, with the token as
password and an arbitrary or empty username.

See also the specifications, e.g. https://github.com/leihs/leihs-admin/blob/master/spec/features/groups/manage-group-users_batch-api_spec.rb,
or the "Example Applications" below.


## Example Applications using the API

*  [ZHdK User and Group Sync for _leihs_](https://github.com/leihs/zhdk-sync)
