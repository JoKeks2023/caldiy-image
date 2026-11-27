# caldiy-image

Builds the unmodified official [calcom/cal.diy](https://github.com/calcom/cal.diy) at a given tag
and pushes it to GHCR. No secrets are baked in; `NEXT_PUBLIC_WEBAPP_URL` is replaced at container start.
