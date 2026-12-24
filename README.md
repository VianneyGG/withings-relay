# withings-relay

A static page used as the OAuth callback URL of a self-hosted app that is not reachable from the
internet. It forwards the query string (`code`, `state`) to `/api/withings/callback` on the
server whose address was typed once in that browser (`localStorage`). It holds no secret, sends
nothing anywhere else, and the code is useless without the app's client secret.
