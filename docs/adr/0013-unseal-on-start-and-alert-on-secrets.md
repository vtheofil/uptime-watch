# 0013. Unseal OpenBao when the machine starts, and alert when secrets stop syncing

- Status: Accepted
- Date: 2026-12-18

## Context

OpenBao starts sealed after every restart and waits for its unseal key
([0008](0008-external-secrets-from-openbao.md)). On 2026-12-01 the laptop
restarted and nobody ran `make openbao-up`: for 17 days External Secrets could
not read anything. Nothing broke, because the Secrets in the cluster keep
their last values, and that is exactly why nobody noticed. Argo CD showed
`secrets` and `root` as Degraded, but nothing told us. A new webhook or deploy
key would silently not have arrived.

## Decision

- **Unseal on start**: a systemd unit (`deploy/openbao/openbao-unseal.service`,
  installed with `make openbao-autounseal`) runs `make openbao-up` once Docker
  is up, at every start of the machine. It reuses the script that already
  unseals by hand.
- **Alerts on the secret flow**, from External Secrets' own metrics (its
  ServiceMonitor turned on): `SecretStoreNotReady` (the store cannot log in,
  15 minutes), `ExternalSecretNotSynced` (one secret fails while the store
  works, 30 minutes) and `ExternalSecretsDown` (no metrics at all). They go to
  Discord and link to the runbook. Unit tests run with the other rules.
- The per-secret alert stays quiet while the store is down (`unless`): one
  message about the cause instead of one per secret, the same idea as
  NoInternet, done in PromQL because the store alert has no namespace to
  match on.

## Consequences

- A restart no longer leaves the secrets unread, and when the automation
  fails anyway, Discord says so within 15 minutes.
- The unseal key stays in a file that this machine reads by itself. On a
  laptop it already was; it is no new risk here, and it would be wrong on a
  server.
- The unit is installed outside git, in `/etc/systemd/system`: a new machine
  needs `make openbao-autounseal` once.

## Alternatives considered

- **Auto-unseal with a cloud KMS**: OpenBao asks a key service for its key.
  Right for a server, where nobody is there to unseal it and the disk is not
  ours; on a laptop it needs cloud credentials on the same machine, a new
  secret to protect the old one.
- **Unseal when a terminal opens** (in `~/.bashrc`): only works if a terminal
  is opened, and slows every one.
- **An unseal container next to OpenBao**: runs exactly when Docker restarts
  OpenBao, but the OpenBao image has no JSON tool to read the init file, so it
  would need its own image or fragile text parsing.
- **Only the alert**: tells us every time, but each restart still needs a
  hand.
