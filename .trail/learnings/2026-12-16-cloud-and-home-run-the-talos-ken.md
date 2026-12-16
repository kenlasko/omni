---
title: Cloud and home run the Talos 1.14 config contract; kubelet host-path mounts were replaced by a shared user volume
author: Ken
date: 2026-12-16
branch: main
cost: { minutes: 1, tokens: 3654 }
id: l-8e25cc19
scope: repo
status: active
replaces: l-ed8905a0
src: agent
touches:
  - patches/cluster.yaml
  - cluster-template-home.yaml
  - cluster-template-cloud.yaml
  - cluster-template-lab.yaml
---

## Decided
The v1.14 config contract drops kubelet extraMounts, so local PVs moved onto a Talos directory UserVolumeConfig `local-data` (mounted at /var/mnt/local-data, visible to kubelet with no mounts). Cloud and home both run v1.14 as of 2026-12-16; lab's template is on v1.14 but the cluster isn't in Omni. On home, Longhorn and CNPG share the volume under longhorn/ and postgresql/.
Local PV paths are immutable: each PV was deleted and recreated at the new path with spec.claimRef pre-binding, after copying data with a busybox pod (migration/copy-to-user-volume.yaml).
The temporary v1.14/ patch folder was folded back into patches/. Control-plane-only documents (KubeAPIServerConfig, KubeAdmissionControlConfig, KubeProxyConfig, the Flannel delete) live in patches/controlplane-cluster.yaml, because Talos rejects them on workers. Patch IDs in Omni come from the template's patch name, not the file path, so moving files gives an empty diff.

## Tried and ruled out
Deleting the generated KubeletConfig (`$patch: delete`) to keep v1alpha1 machine.kubelet: loses Omni's kubelet image pin.

## Watch out
A sync that changes the contract and the new-format patches together deadlocks on an unlocked cluster: lock, sync, unlock, sync.
Local validation with a fresh `talosctl gen config --talos-version v1.14` adds an UnattendedInstallConfig that conflicts with machine.install; Omni does not generate it, so delete it from the local base before validating.

In the code: patches/user-volumes.yaml, patches/controlplane-cluster.yaml, patches/cluster.yaml, cluster-template-home.yaml, cluster-template-cloud.yaml, cluster-template-lab.yaml.
