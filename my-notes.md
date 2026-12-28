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
- Terraform can reuse a shared provider plugin cache across configurations. Set `TF_PLUGIN_CACHE_DIR` to a directory that Terraform may use to store downloaded provider packages, for example:

  ```bash
  export TF_PLUGIN_CACHE_DIR="$HOME/.terraform.d/plugin-cache"
  mkdir -p "$TF_PLUGIN_CACHE_DIR"
  ```

  This avoids downloading and storing the same provider installation files separately for every configuration.

- `.terraform.lock.hcl` is Terraform's dependency lock file. It should be committed to Git so collaborators and automation use the same provider selections and package checksums.
- The lock file records provider source addresses and version selections, the provider's package checksums, and hashes for supported operating system and architecture combinations. It lets Terraform verify that the provider package is authentic and unchanged. It does not store Terraform state or resource values.
