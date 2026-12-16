---
title: "Cloud cluster can't move to the Talos 1.14 config contract until its kubelet host-path mounts are replaced by a user volume"
author: Ken
date: 2026-12-16
branch: main
cost: { minutes: 32, tokens: 146967 }
id: l-ed8905a0
scope: repo
status: active
src: agent
touches:
  - cluster-template-cloud.yaml
  - cluster-template-home.yaml
  - cluster-template-lab.yaml
  - patches/user-volumes-cloud.yaml
  - tests/user-volume-test.yaml
  - migration/copy-uptime-kuma.yaml
  - migration/copy-to-user-volume.yaml
---

## Decided
- Cloud stays on config contract v1.13 for now. The v1.14 contract makes Omni generate a KubeletConfig document, and Talos then rejects any v1alpha1 machine.kubelet block, extraMounts included. KubeletConfig has no extraMounts field, and upstream has no replacement (siderolabs/talos#14365).
- Cloud's kubelet extraMounts ARE needed: workloads there use `local:` PersistentVolumes on /var/* paths, which kubelet must see. Don't just drop them.
- Migration path (proposed, not yet done): on v1.13, add a UserVolumeConfig with `volumeType: directory` (mounted at /var/mnt/<name>, no repartition). Then, one app at a time: stop it, `cp -a` the data into the volume (keep the original as rollback), and recreate the PV/PVC with the new path (spec.local.path is immutable). Next remove extraMounts while still on v1.13 to prove nothing depends on them, and only then switch to v1.14.
- The 1.13 -> 1.12 -> 1.14 field moves that convert cleanly: CNI none = `$patch: delete` on KubeFlannelCNIConfig; proxy disabled = KubeProxyConfig enabled:false; admissionControl = KubeAdmissionControlConfig; apiServer.certSANs = KubeAPIServerConfig certExtraSANs; allowSchedulingOnControlPlanes = KubeNodeConfig taint removed with `$patch: delete` under the taint key; hostDNS = ResolverConfig.hostDNS; kubelet extraConfig/extraArgs = KubeletConfig config/extraArgs.
- Hostname with contract >= v1.12: patch HostnameConfig with `auto: "off"` + `hostname:`. A hostname alone fails because Omni's generated doc has auto: stable.
- Apps come from an ApplicationSet with no ignoreApplicationDifferences, so a manual change to an Application's syncPolicy (kubectl patch, argocd app set) is overwritten on the next reconcile. The supported pause is `autoSync: false` in the app's overlay argocd-override.yaml, committed and pushed; the appset then renders `automated.enabled: false`. It took effect ~30s after the push.
- Needed whenever live surgery must not be undone by selfHeal (e.g. scaling a StatefulSet to 0, or deleting/recreating a PV whose immutable spec.local.path changes). Set autoSync back to true in the same commit as the real change.
- Per-app procedure on cloud (done for uptime-kuma, grafana, alertmanager): pause ArgoCD auto-sync in git, stop the workload, copy /var/<dir> to /var/mnt/local-data/<dir> with a one-shot busybox pod (cp -a, then diff -r), delete the PVC and then the PV (Retain + local never deletes files), and push the new path with autoSync back on. The old /var/<dir> stays as rollback.
- spec.local.path is immutable, so delete-and-recreate is the only way; ArgoCD can't apply it in place.
- Prometheus-operator workloads (alertmanager, prometheus) are stopped through the CR (`spec.replicas: 0`), not the StatefulSet; the operator reverts a direct scale. ArgoCD restores the CR replicas on the re-enabled sync.
- When the PVC doesn't name its PV, pre-bind from the PV side with spec.claimRef. Don't add volumeName to an operator volumeClaimTemplate: StatefulSet volumeClaimTemplates are immutable.

## Tried and ruled out
- Deleting the generated KubeletConfig (`$patch: delete`) so v1alpha1 machine.kubelet validates: it does validate, but Omni pins the kubelet image (the Kubernetes version) in that document, so kubelet would likely fall back to Talos's default and Omni's Kubernetes upgrades would stop controlling it.

## Watch out
- Patches are shared between home and cloud; converting them in place breaks whichever cluster is still on the older contract. Put the v1.14 versions in separate files.
- Not yet verified: that kubelet sees /var/mnt without extraMounts, and how a directory user volume is laid out. Test with a throwaway local PV before migrating real data.
- Home: a Talos 1.14 setting (SecurityProfileConfig workloadIsolation) breaks the in-tree iSCSI plugin. Upgraded clusters don't get it unless it's added; check whether Omni's v1.14 contract adds it before moving home.
- /var/vaultwarden and /var/redis have no PVs in the k8s repo; they may be stale.
- Reproduce Omni dry-run locally: `talosctl gen config ... --talos-version v1.14`, then `talosctl machineconfig patch` with the patches, then `talosctl validate --mode metal`. An install-disk error appears only locally.

In the code:
- omni/patches/controlplane-cloud.yaml (the 11 extraMounts), omni/cluster-template-cloud.yaml (configContract v1.13)
- k8s/manifests/*/overlays/cloud/volume*.yaml (local PVs on /var/*)
- From a non-interactive shell, kube context `omni-cloud` hangs (Omni OIDC login); context `cloud` (direct API backdoor) works.
- Check `git status -sb` before pushing: Renovate merges land on main constantly, so a local commit is often behind and the push is rejected.

- manifests/<group>/<app>/overlays/<cluster>/argocd-override.yaml -> `autoSync: false`
- argocd-appsets/base-appset.yaml templatePatch: `{{- if ne .autoSync false }}` selects automated vs `enabled: false`
- verify: kubectl --context cloud -n argocd get application <app> -o jsonpath='{.spec.syncPolicy.automated}'
- Pausing promstack pauses prometheus too (same ArgoCD app).
- After the push, the ApplicationSet can take ~3 min to pick it up; the app briefly shows Degraded while pods start.
- Kubelet sees /var/mnt/local-data without extraMounts (confirmed on onode1, Talos 1.14.8, contract v1.13).

- copy pod: omni/migration/copy-to-user-volume.yaml (set DIRS; kubectl --context cloud -n <ns> apply -f ...)
- manifests/monitoring/promstack/overlays/cloud/volumes.yaml (claimRef example)
- helm/baseline: persistentVolume.localPath + PVC volumeName for the chart's local-path type
