# Sentry provisioning

## Per sentry

- 2 vCPU, 4 GB, 80 GB NVMe minimum
- `max_num_inbound_peers = 64`, `max_num_outbound_peers = 24`
- Firewall allows 26656 from anywhere, 26657 from the operator range only
- No validator key, `priv_validator_key.json` absent

## Symmetry check

Every sentry must list the other sentries and the signer in `persistent_peers`.
Asymmetric configs are the usual cause of "node has one peer" incidents.
