# Terraform Use Cases

1. **Multi-cloud deployments**
2. **Application infrastructure** — deploy, scale, and monitor infrastructure, including N-layer architectures.
3. **Self-service clusters**
4. **Policy compliance and management** — for example, policy as code with Sentinel.
5. **PaaS application setup** — for example, Heroku.
6. **Software-defined networking**
7. **Kubernetes**
8. **Parallel environments**
9. **Software demos**

# Terraform Core vs. Providers

## Terraform Core

Core builds the dependency graph, creates plans, and manages state.

## Providers

A provider authenticates to a platform and translates Terraform's resource lifecycle operations into that platform's API. Its schema and implementation define how configuration changes are handled, including when a change requires replacing a resource.

Providers do **not** manage Terraform state, create plans, or determine the order of operations; those are Core responsibilities.

# Provider Registry Tiers

1. **Official** — published by HashiCorp.
2. **Partner** — published by a verified HashiCorp Technology Partner Program (TPP) partner.
3. **Community** — published by an unverified publisher.

# Custom Provider Local Names

The local name assigned to a provider in `required_providers` is used to refer to that provider in Terraform configuration. Resource and data source type names conventionally imply a provider based on their prefix. If a provider's local name differs from the type-name prefix, use the `provider` meta-argument to select the intended provider.

```hcl
terraform {
  required_providers {
    cloud = {
      source = "example/mycloud"
    }
  }
}

data "mycloud_account" "example" {
  provider = cloud
}

resource "mycloud_instance" "example" {
  provider = cloud
}
```

Here, `cloud` is the provider's local name, while the `mycloud_` resource and data source prefixes would conventionally imply a provider named `mycloud`. The explicit `provider = cloud` selects the declared provider.

# Terraform Working Directory and Dependency Lock File

- `.terraform/` is Terraform's local working directory. It stores downloaded provider plugins and modules, backend information, and other local initialization data. Add `.terraform/` to `.gitignore` because this directory is generated locally and should not be committed.
- Terraform can reuse a shared provider plugin cache in a shared directory across configurations.

  This avoids downloading and storing the same provider installation files separately for every configuration.

- `.terraform.lock.hcl` is Terraform's dependency lock file. It should be committed to Git so collaborators and automation use the same provider selections and package checksums.
- The lock file records provider source addresses and version selections.

# Dependency Lock File

- It belongs to the configuration as a whole, not to individual child modules.
- The lock file pins Terraform provider versions, not module versions.

## Lock File Checksums

- `terraform providers lock` — updates provider checksum information in the lock file.
- `terraform providers lock -platform=linux_amd64` — records checksums for the specified platform.

> [!WARNING]
> Do not hand-edit it. Manual edits may be lost, and hashes must match.

> **ON THE EXAM**
>
> Both version and constraints are recorded, so you can see the decision and the rule that produced it side by side.

# Versioning for Terraform and Providers

- **Root module** — set both maximum and minimum versions.
- **Child module** — set a minimum version and avoid upper bounds that unnecessarily restrict consumers.
- Terraform combines all applicable restrictions and selects the highest version allowed by those constraints.

# State File

Reading raw state file is not supported, the format is internal and may change.

# Three Things Called Refresh

| What you write | What it does |
| --- | --- |
| Default plan or `apply` | Refreshes every resource, then compares against configuration |
| `-refresh=false` | Skips the query. Plans from cached attributes, which may be stale |
| `plan -refresh-only` | Compares state against reality only. Proposes no infrastructure changes |
| `apply -refresh-only` | Writes those findings into state, after you approve them |
| `terraform refresh` | Deprecated since 0.15.4. Updates state with no preview and no prompt |

# The Init Flags Worth Knowing

| Flag | What it does |
| --- | --- |
| `-upgrade` | Re-resolve providers and modules against current constraints, ignoring the lock |
| `-reconfigure` | Reinitialise the backend, discarding existing configuration. No state migration |
| `-migrate-state` | Reinitialise the backend and offer to copy existing state across |
| `-backend-config=...` | Supply backend settings from a file or key-value pair at init time |
| `-input=false` | Never prompt. Essential in automation, where there is nobody to answer |
| `-get=false` | Skip module installation. Rarely useful outside constrained environments |

# Terraform `fmt` Options

| Option | Effect |
| --- | --- |
| `-check` | Do not write. Exit non-zero if any file needs formatting |
| `-diff` | Show what would change, as a diff |
| `-recursive` | Process subdirectories too. Off by default |
| `-list=false` | Suppress the list of filenames that were or would be changed |
| `-write=false` | Do not overwrite files. Implied by `-check` |

# Terraform `validate`

Run `terraform init -backend=false` first to initialize the working directory and install providers and modules locally. Terraform also needs access to provider and module schemas during validation.

- **Needs:** initialized working directory with providers and modules.
- **Does not need:** variable values, external APIs, state and remote backend state.
- Checks attribute names and value types for resources and modules.
- Checks references that cannot be resolved, including invalid references, missing required arguments, and incompatible argument values.
- `terraform validate -json` outputs the validation result in JSON format.

# Terraform `show`

Shows plan and state files in a human-readable format.

- `terraform show -json` outputs the plan or state file in JSON format.

# Terraform `console`

An interactive prompt for evaluating expressions against the configuration and state.

- Reads state, so it can evaluate expressions against real values rather than hypothetical ones.
