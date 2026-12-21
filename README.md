# AxLabs: cloud-init scripts

Public cloud-init files for VMs.

If you don't know much about cloud-init, [start here](https://cloudinit.readthedocs.io/en/latest/).

## Example

Paste the following into your Cloud provider's user-data field (e.g. the
**Cloud config** box in the Hetzner Cloud Console). The very first line must
be `#include` — this is cloud-init's documented
["Include file" format](https://docs.cloud-init.io/en/latest/explanation/format/include.html).
Each following line is one URL whose contents are fetched and merged at boot:

```
#include
https://raw.githubusercontent.com/AxLabs/cloud-init/main/cloud-init-ssh.yaml
https://raw.githubusercontent.com/AxLabs/cloud-init/main/cloud-init-swap-config.yaml
```

If you would like to add/remove scripts, add them as an URL.

### Why not `#cloud-config` with `#include-url:`?

That variant (previously shown here) does **not** work and is a dangerous
failure mode:

- `#include-url:` is not a valid cloud-init user-data header (see the
  [headers reference](https://docs.cloud-init.io/en/latest/reference/config-format-headers.html)).
- Inside a `#cloud-config` document, YAML parses `#include-url:` as a
  **comment**, so the document reduces to a top-level *list* of URL strings.
- cloud-config must be a mapping — cloud-init rejects the list and applies
  **nothing** (no SSH hardening, no swap), while the boot otherwise succeeds
  silently.
