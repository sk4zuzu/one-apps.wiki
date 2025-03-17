[//]: # ( vim: set wrap : )

# Overview

OneKE is a minimal [hyperconverged](https://en.wikipedia.org/wiki/Hyper-converged_infrastructure) Kubernetes platform, provided by OpenNebula out of the box. OneKE is based on [RKE2 - Rancher's Next Generation Kubernetes Distribution](https://docs.rke2.io/) and includes preinstalled components to handle persistence, ingress traffic and on-prem load balancing.

## Download

The latest version of OneKE can be downloaded from the OpenNebula public Marketplace:

* [Service OneKE 1.31](https://marketplace.opennebula.io/appliance/e73d2dda-1816-4f47-981f-72f1255f94ac)
* [Service OneKE 1.31 Airgapped](https://marketplace.opennebula.io/appliance/9378a80f-7556-46d2-8a89-43c8b03162e6)

## Components

| Component                 | Version        |
|---------------------------|----------------|
| Ubuntu                    | 22.04 LTS      |
| Kubernetes/RKE2           | v1.31.3+rke2r1 |
| CNI/RKE2                  | v1.31.3+rke2r1 |
| Longhorn                  | 1.7.2          |
| MetalLB                   | 0.14.8         |
| Traefik                   | 3.0.0          |
| Contextualization package | 6.10.0         |

## Requirements

* OpenNebula version: >= 6.4
* [OneFlow](https://docs.opennebula.io/stable/management_and_operations/multivm_service_management/overview.html) and [OneGate](https://docs.opennebula.io/stable/management_and_operations/multivm_service_management/onegate_usage.html) for multi-node orchestration.
* Recommended Memory per VM: 512 MB (**vnf**), 3 GB (**master**), 3 GB (**worker**), 3 GB (**storage**).
* Minimal Cores (VCPU) per VM: 1 (**vnf**), 2 (**master**), 2 (**worker**), 2 (**storage**).

# Release Notes

Details for each release are available on the [releases page](https://github.com/OpenNebula/one-apps/releases), which provides comprehensive information for every version.

| | [OneKE 1.27](https://marketplace.opennebula.io/appliance/7c82d610-73f1-47d1-a85a-d799e00c631e) | [OneKE 1.29](https://marketplace.opennebula.io/appliance/591dd3f1-220f-46a5-83f4-31031c753b8a) | [OneKE 1.31](https://marketplace.opennebula.io/appliance/e73d2dda-1816-4f47-981f-72f1255f94ac)
|-----------------------------------------|---------------------|---------------------|---------------------|
| [Virtual Router](vr_intro)              | 6.8.1-1.20240131    | 6.10.0-1-20240515   | 6.10.0-3-20250218   |
| [RKE2](https://docs.rke2.io/)           | 1.27.2+rke2r1       | 1.29.4+rke2r1       | v1.31.3+rke2r1      |
| [Helm](https://github.com/helm/helm)    | 3.11.3              | 3.14.4              | 3.16.3              |
| [Longhorn](https://longhorn.io/)        | 1.4.1               | 1.6.1               | 1.7.2               |
| [MetalLB](https://metallb.universe.tf/) | 0.13.9              | 0.14.5              | 0.14.8              |
| [Traefik](https://traefik.io/traefik/)  | 23.0.0              | 28.0.0              | 28.0.0              |
| CLEANER                                 | ruby:2.7-alpine3.16 | ruby:3.3-alpine3.18 | ruby:3.3-alpine3.18 |
