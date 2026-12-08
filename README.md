# CPF-GitOps

Desired state of every Common Provenance Framework environment. FluxCD reconciles
each cluster from an OCI artifact published to Harbor by `.github/workflows/publish.yml`,
tagged `0.<run>.<attempt>` and `latest`. Clusters follow the highest version tag.

## Layout

| Path | Contents |
| --- | --- |
| `credentials/base/` | Job generating the password secrets a namespace lists in `SECRETS`, each only when missing |
| `credentials/organization/` | `postgres-superuser`, `nro-db` and `neo4j`, plus `nro-certs` from `pki/trusted-party/` |
| `credentials/environment/` | `postgres-superuser` and `e2e-orchestrator-db`, plus `org-pki` and the `trusted-party-certificate` ConfigMap from `pki/` |
| `pki/` | public demo PKI, for the test environment only (see [Demo PKI](#demo-pki)) |
| `infrastructure/` | postgres-16, neo4j, nro-db-bootstrap Job |
| `infrastructure/environment/` | postgres-16, e2e-db-bootstrap Job creating the orchestrator's `e2edb` |
| `apps/core/` | nro-service, cpf-storage |
| `harness/` | cpf-e2e-orchestrator, org-sim-service |
| `e2e/` | Job starting the E2E suite, re-created whenever a chart changes |
| `clusters/<env>/bootstrap.yaml` | per-environment entrypoint, applied by hand once, reconciled by `cpf-<env>-sync` afterwards |
| `clusters/<env>/cpf-<org>.yaml` | organization namespace running its own databases, nro-service and cpf-storage |
| `clusters/<env>/e2e.yaml` | harness stage, and the E2E stage depending on it and on the core stage of every organization namespace |
| `clusters/_template/bootstrap.yaml` | starting point for a new environment |
| `clusters/_template/org.yaml` | starting point for a new organization namespace |

Manifests under `infrastructure/` and `apps/` are environment-agnostic. Everything
that differs between environments lives in the `cpf-<env>-settings` ConfigMap and is
injected through Flux `postBuild` substitution. `NAMESPACE` is set on the `apps/core`
Kustomization itself and makes the service URLs fully qualified, e.g.
`http://cpf-store.<namespace>.svc.cluster.local:8080`.

Service chart versions are not pinned: each service `OCIRepository` selects the
highest published semver, so a chart release reaches every cluster on its own.
These `OCIRepository` objects live in `cozy-fluxcd`, defined in `bootstrap.yaml`,
and are shared by all organization namespaces, so every organization picks up a
chart release at the same moment.
The postgres and neo4j chart versions stay pinned in the settings ConfigMap.

## Environments

| Environment | Cluster | Namespace |
| --- | --- | --- |
| qa | kubernetes-qa | cpf, cpf-org-a, cpf-org-b, cpf-org-c |

## Adding an organization namespace

```
sed 's/ENVIRONMENT_NAME/qa/g; s/ORG_NAME/org-d/g' clusters/_template/org.yaml > clusters/qa/cpf-org-d.yaml
```

Add `- name: cpf-qa-org-d-core` to the `dependsOn` list in `clusters/qa/e2e.yaml`.
Commit both; `cpf-qa-sync` applies them, no manual apply needed. The services are then
reachable as `nro-service.cpf-org-d.svc.cluster.local:8020` and
`cpf-store.cpf-org-d.svc.cluster.local:8080`.

## Adding an environment

```
cp clusters/_template/bootstrap.yaml clusters/dev/bootstrap.yaml
sed -i 's/ENVIRONMENT_NAMESPACE/cpf-dev/g; s/ENVIRONMENT_NAME/dev/g' clusters/dev/bootstrap.yaml
```

Adjust the settings ConfigMap, commit, then apply it once against the target cluster:

```
kubectl apply -f clusters/dev/bootstrap.yaml
```

Nothing under `infrastructure/` or `apps/` changes. Later edits to
`clusters/dev/bootstrap.yaml` need no second apply; `cpf-dev-sync` reconciles them
from the published artifact.

## Reconciliation order

```
environment namespace:   sync  ->  credentials/environment   ->  infrastructure/environment  ->  harness
organization namespace:  sync  ->  credentials/organization  ->  infrastructure              ->  apps/core
all organizations:       harness, apps/core of every organization  ->  e2e
```

The credentials stage creates each password secret only when it is missing, so existing
passwords are never rotated, and applies the demo PKI. The infrastructure stage then creates
or updates the database role and database from those secrets: `nro-db-bootstrap` for `nrodb`
in organization namespaces, `e2e-db-bootstrap` for the orchestrator's `e2edb`. Both Jobs
finish before the next stage starts.

The e2e stage shares the organization stages' source, so Flux starts it only once
the harness and every organization's core stage have applied the same release revision.
Its Job then waits until every HelmRelease has deployed the chart version and Git SHA
bundled in that revision, and calls the orchestrator's `/api/v1/suite/start` with a
deployment record: chart versions, Git SHAs, chart and image digests, source revisions.
When a newer chart is published meanwhile, the Job fails and the newer revision's Job
starts the suite instead.

`apps/core` additionally orders `cpf-storage` after `nro-service` through the
HelmRelease `dependsOn` field.

Organization stages read from the `cpf-<env>-release` ExternalArtifact, which the
`cpf-<env>-release` ArtifactGenerator builds from the GitOps artifact, both service
charts and both harness charts. A chart release is therefore a new revision for every
organization stage.

## Demo PKI

`pki/` holds public demo material already published in other repositories of the
organization. **It is meant for the test environment only and must never protect real data**.

| Files | Origin | Becomes |
| --- | --- | --- |
| `pki/trusted-party/tp.pem`, `tp.key`, `ca.pem` | Trusted Party demo certificate and key, and the trusted root CA, from `dbprov_trusted_party/config/certificates` in components-generator | Secret `nro-certs` in every organization namespace |
| `pki/organization-simulator/int2.pem`, `int2.key`, `int1.pem` | issuing intermediate authority of org-sim-service and the intermediate above it, from `pki/` in org-sim-service | Secret `org-pki` in the environment namespace |
| `pki/trusted-party/tp.pem` | the same Trusted Party certificate | ConfigMap `trusted-party-certificate` in the environment namespace, read by the orchestrator as `TRUSTED_PARTY_CERTIFICATES` |

The root CA signs `tp.pem` and `int1.pem`, and `int1` signs`int2.pem`.

## Prerequisites per cluster

- FluxCD addon enabled on the Cozystack tenant cluster.
- Service and harness Helm charts published to `oci://cerit.io/commonprovenanceframework`.
