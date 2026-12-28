# Security Policy

## Reporting a vulnerability

Please report a vulnerability privately — **do not open a public issue**.

- Email: `security@getashop.app`
- Or use GitHub's private reporting on this repository
  (**Security** → **Report a vulnerability**).

Include the affected endpoint or file, the steps to reproduce, and what an
attacker gains. You will get an acknowledgement within three working days
and a status update at least every two weeks until the report is closed.

## The credential is the security boundary

This server has **no user accounts and no login**. Access is a bearer
credential (`mcp_…`) that names one tenant, one administrator and one
branch.

- A credential grants **the same rights as the administrator who created
  it**, on that tenant — read *and* write.
- The raw token is shown **once**, at issue time. Only its SHA-256 is
  stored, so a database dump yields hashes rather than usable credentials.
- Revoking a credential takes effect **immediately**: the server re-checks
  the credential on every call, and a running stdio server re-checks it on
  every message.

If a credential leaks: revoke it in the admin panel (**Settings → MCP**),
then create a new one. Do not wait for it to expire.

## The credential must be kept secret

A credential is a full-access key to a shop's books. Treat the config file
that holds it the way you would treat a `.env` file: do not commit it, do
not paste it into a chat, and do not give it to an agent you do not trust.

## Disclosure

We ask for reports to be made privately and give a reasonable period for a
fix before public disclosure. We will credit the reporter unless they ask
not to be named.
