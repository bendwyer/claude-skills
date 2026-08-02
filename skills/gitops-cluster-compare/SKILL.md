---
name: gitops-cluster-compare
description: >
  Compare a Flux resource across two or more Kubernetes clusters via the Flux MCP server
  to find configuration drift. Use when asked to diff, compare or reconcile a
  HelmRelease, Kustomization, GitRepository, OCIRepository, ResourceSet or FluxInstance
  between clusters, or to work out why the same resource behaves differently in one
  cluster than another.
---

# Flux Cluster Comparison

Compare one Flux resource across clusters and report where they diverge.

This complements `gitops-cluster-debug`, which debugs a single cluster. Use that one
for "why is this failing"; use this one for "why does this differ from over there".

## Gather, per cluster

Repeat for each cluster in scope:

1. `get_kubeconfig_contexts` to list contexts, then `set_kubeconfig_context` to switch.
2. `get_flux_instance` to record the Flux Operator version and settings. Differing
   operator or controller versions explain differences that otherwise look like
   config drift, so establish this before comparing anything else.
3. `get_kubernetes_resources` for the resource itself.
4. If the spec has `valuesFrom` or `substituteFrom`, fetch every referenced ConfigMap
   and Secret. A resource whose spec is byte-identical across clusters can still
   behave differently because a referenced ConfigMap differs, and that is the most
   common cause worth ruling out early.

Secrets come back with keys and empty values, so compare which keys exist, never
their contents.

## Compare

**`spec` is the comparison.** It is the desired state and the only part that should
be expected to match. Report every difference in it.

`status` and `events` are the current state and will legitimately differ between
clusters: different revisions, timestamps, reconcile counts. Read them for evidence
about *why* a spec difference matters, not as drift in themselves.

Rank findings by whether they change behaviour. A different `interval` or a
different chart version is worth leading with; a different `lastHandledReconcileAt`
is noise.

## Report

State which clusters were compared and at which Flux versions, then the spec
differences, then any referenced ConfigMap or Secret key differences. If the specs
match, say so plainly and point at the version or status evidence that explains the
behavioural difference instead.
