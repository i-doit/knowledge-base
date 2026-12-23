---
title: Hotfixes
description: Hotfixes for the current i-doit version
icon: fontawesome/solid/bug-slash
lang: en
---

# Hotfixes

!!! success "Hotfixes for version **39**"

A hotfix fixes a specific bug and is provided as a ZIP file. You extract the ZIP file in the **installation directory** of i-doit and confirm overwriting existing files.

Hotfixes for older versions can be found in the [Hotfix Archive](hotfix-archive/index.md).

!!! tip "Recommendation"
    Only apply hotfixes if they are necessary for the proper operation of your installation or if support requests you to do so. Always create a [backup of i-doit](../../maintenance-and-operation/backup-and-restore/index.md) beforehand. If you contact support after applying a hotfix, please mention that you have done so.

!!! warning "**Consent**"
    By downloading a hotfix, you confirm that you have fully read and understood the above notices.

## Application on GNU/Linux

```sh
sudo cp i-doit_<version>_hotfix_<description>_<ticket>_<commit>.zip /var/www/html/
cd /var/www/html/
sudo -u www-data unzip i-doit_<version>_hotfix_<description>_<ticket>_<commit>.zip
sudo rm i-doit_<version>_hotfix_<description>_<ticket>_<commit>.zip
```

## Application on Windows

[![Extract](../../assets/images/en/system-administration/hotfixes/example-windows-zip.png)](../../assets/images/en/system-administration/hotfixes/example-windows-zip.png)

Path for the **i-doit Windows installer**:

```txt
C:\ProgramData\i-doit\apache-2.4\htdocs
```

Path for the **i-doit Discovery installer**:

```txt
C:\ProgramData\i-doit-discovery\apache-2.4\htdocs
```

* * *

## i-doit core

### View right on a single object allows creating objects of its object type (ID-12785)

[i-doit_39_hotfix_ID-12785_f6dc741.zip :material-file-download:](../../assets/downloads/hotfixes/39/i-doit_39_hotfix_ID-12785_f6dc741.zip){ .md-button .md-button--primary }

### Saving "SIM card" removes the SIM card from other objects without a logbook entry (ID-12718, ID-12719)

[i-doit_39_hotfix_ID-12718_e85fcb1.zip :material-file-download:](../../assets/downloads/hotfixes/39/i-doit_39_hotfix_ID-12718_e85fcb1.zip){ .md-button .md-button--primary }

### Install and update add-ons in the Add-on & Subscription Center (ID-12679)

[i-doit_39_hotfix_ID-12679_417db18.zip :material-file-download:](../../assets/downloads/hotfixes/39/i-doit_39_hotfix_ID-12679_417db18.zip){ .md-button .md-button--primary }

### LDAP login fails for users without a local password (ID-12645)

[i-doit_39_hotfix_ID-12645_860c18e.zip :material-file-download:](../../assets/downloads/hotfixes/39/i-doit_39_hotfix_ID-12645_860c18e.zip){ .md-button .md-button--primary }

* * *

## Replacement Add-on

### TypeErrors when selecting objects to swap (SWAPCI-47)

[Swapci_1.6_hotfix_SWAPCI-47_c1d34a3.zip :material-file-download:](../../assets/downloads/hotfixes/swap-ci/Swapci_1.6_hotfix_SWAPCI-47_c1d34a3.zip){ .md-button .md-button--primary }

* * *

## Flows Add-on

### Do not fill other fields than selected

[Flows_1.3.0_hotfix_FLOW-473_9c5485d.zip :material-file-download:](../../assets/downloads/hotfixes/flows/Flows_1.3.0_hotfix_FLOW-473_9c5485d.zip){ .md-button .md-button--primary }

### Fix AutomationsButtons is not assigned error in the GUI (FLOW-428)

!!! note "You need to install the fixed Version via the [Admin-Center](../admin-center.md)."

[hotfix-i-doit-flows-1.3.0.zip :material-file-download:](../../assets/downloads/hotfixes/flows/hotfix-i-doit-flows-1.3.0.zip){ .md-button .md-button--primary }

## JDisc Connector

### Importing layer-3-nets causes duplicated link-local nets (JDisc-112)

??? info "This Hotfix is a new JDisc version and can be installed either bei extracting the file at the i-doit directory or by installing it like a normal add-on"

[module-i-doit-jdisc-1.0.5.zip :material-file-download:](../../assets/downloads/hotfixes/jdisc/module-i-doit-jdisc-1.0.5.zip){ .md-button .md-button--primary }
