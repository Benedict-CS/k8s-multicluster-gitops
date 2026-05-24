# Multi-Cluster GitOps Manifests

## Overview

This repository contains the **Kubernetes Manifests** and **Helm Charts** used for the automated deployment and lifecycle management of applications within the [Hybrid Cloud Multi-Cluster K8s Infrastructure](https://github.com/Benedict-CS/k8s-multicluster-infrastructure).

This repository serves as the **Single Source of Truth** for the GitOps pipeline.

## GitOps Workflow

The manifests in this repository are continuously monitored and synchronized to the Kubernetes clusters using **Flux CD** and **Argo CD**. 

1.  **Configuration**: Define application state, scaling, and propagation policies.
2.  **Versioning**: All changes are version-controlled and peer-reviewed.
3.  **Automation**: FluxCD detects changes in this repository and automatically applies them to the workload clusters.
4.  **Propagation**: Integration with **Karmada** ensures that manifests are correctly distributed across multiple clusters based on defined `PropagationPolicies`.

## Contents

*   **Helm Charts**: Packaged application definitions with customizable `values.yaml`.
*   **FluxCD Configuration**: Custom Resources (CRDs) for managing GitSources and HelmReleases.
*   **Propagation Policies**: Rules for distributing workloads across different clusters (e.g., `ClusterPropagationPolicy`).
*   **Network Policies**: Multi-cluster network security definitions.

## Related Repositories
*   [k8s-multicluster-infrastructure](https://github.com/Benedict-CS/k8s-multicluster-infrastructure): The core system documentation, lab guides, and architecture for this project.
