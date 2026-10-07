Authentication in _leihs_
=========================

Users sign in via an _authentication system_. leihs provides two kinds:

1. the built-in **password authentication** (authentication system with the id `password`), and
2. any number of **external authentication systems**, which are bound to leihs via
   an API. See [External Authentication](external_authentication).

leihs has no built-in LDAP support. To authenticate users against LDAP or
Active Directory, use an external authentication system, e.g. an adapter that
talks to LDAP/AD.


Authentication systems
----------------------

Authentication systems are managed by System-Admins in the admin interface under
`/admin/system/authentication-systems/`. Each system has, among others:

* an `id` (lowercase letters, digits, `_` and `-`, starting with a letter),
* a `name` and a `description`,
* a `type`, either `password` or `external`,
* `enabled` and a `priority`; available systems are offered ordered by priority (highest first).

A user can sign in via a system if the user is assigned to it directly or via a
group. Admins assign users and groups to authentication systems.


Password authentication
-----------------------

Signing in with a password additionally requires that password sign-in is
enabled for the user (`password_sign_in_enabled`).

Users who have forgotten their password can request a password reset link by
e-mail (`/forgot-password`). Admins can also create a reset link for a user in
the admin interface ("Reset Password" on the user page).
