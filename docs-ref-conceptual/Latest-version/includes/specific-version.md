---
ms.topic: include
ms.custom: devx-track-azurecli
---

To download the 64-bit MSI for a specific version, replace `<version>` in
`https://azcliprod.blob.core.windows.net/msi/azure-cli-<version>-x64.msi`. For example, the 64-bit
MSI URL for Azure CLI [2.51.0][02] is
`https://azcliprod.blob.core.windows.net/msi/azure-cli-2.51.0-x64.msi`.

32-bit MSIs were published through Azure CLI 2.94.0. Their URLs use
`https://azcliprod.blob.core.windows.net/msi/azure-cli-<version>.msi` without the `-x64` suffix.

Available Azure CLI versions can be found at [Azure CLI release notes][01]. The 64-bit MSI is
available from version [2.51.0][02].

<!-- link references -->

[01]: ../release-notes-azure-cli.md
[02]: /cli/azure/release-notes-azure-cli#august-01-2023
