# sentry-topology

Why the signer is not on the internet, and how the shape works.

```
        internet
           |
   [sentry-a]  [sentry-b]   <- public, high peer caps
        \        /
         [signer]             <- private, pex off, 3 peers
```

## Rules

- Signer has `pex = false` and lists only its sentries
- Sentries have `pex = true` and no key material
- Signer RPC bound to loopback, reached over an SSH tunnel
- Sentries in at least two providers so one outage does not blind the node

## Why

A public signer is one p2p bug away from a leaked key. Sentries absorb peer
churn; the signer only ever sees its own infrastructure.
