# Release Process

This repo contains five helm charts: [edb-postgres-for-kubernetes](./charts/edb-postgres-for-kubernetes)
, [edb-postgres-for-kubernetes-lts-1-28](./charts/edb-postgres-for-kubernetes-lts-1-28)
, [edb-postgres-for-kubernetes-lts-1-31](./charts/edb-postgres-for-kubernetes-lts-1-31)
, [edb-postgres-distributed-for-kubernetes](./charts/edb-postgres-distributed-for-kubernetes), and
[edb-cloudnativepg-global-cluster](./charts/edb-cloudnativepg-global-cluster).
All the charts are available through a single [repository](http://enterprisedb.github.io/edb-postgres-for-kubernetes-charts),
but should be released separately as their versioning might be unlinked, and the
latter depends on the former.

**IMPORTANT**: We should run the below procedures against the latest point
release of each EDB operator.
I.e., even if we have several supported release
branches, we will only target the most advanced point release.

**Exception**: each `edb-postgres-for-kubernetes-lts-X-Y` chart tracks the
PG4K `X.Y.x` LTS line specifically, not the overall latest PG4K release. When
releasing an LTS chart, always target the latest point release **within its
own series**, never the newest tag across all lines.

## Charts

1. [Releasing the `edb-postgres-for-kubernetes` and `edb-postgres-for-kubernetes-lts` charts](#releasing-the-edb-postgres-for-kubernetes-and-edb-postgres-for-kubernetes-lts-charts)
2. [Releasing the `edb-postgres-distributed-for-kubernetes` or `edb-cloudnativepg-global-cluster` chart](#releasing-the-edb-postgres-distributed-for-kubernetes-chart)

## Releasing the `edb-postgres-for-kubernetes` and `edb-postgres-for-kubernetes-lts` charts

The steps are the same for the `edb-postgres-for-kubernetes` chart and for
every LTS chart. Start by selecting the chart you are releasing:

```bash
CHART="edb-postgres-for-kubernetes" # or "edb-postgres-for-kubernetes-lts-1-28", "edb-postgres-for-kubernetes-lts-1-31"
```

An LTS chart packages the EDB Postgres for Kubernetes (PG4K) operator for
one LTS line specifically. Unlike `edb-postgres-for-kubernetes`, it must
**never** track the overall latest PG4K release: only point releases within
its own series.

To create a new release of the selected chart, follow these steps:

1. Check the current chart version by inspecting the `version` field in
   `charts/$CHART/Chart.yaml`.

    ```bash
    OLD_VERSION=$(yq -r '.version' charts/$CHART/Chart.yaml)
    OLD_PG4K_VERSION=$(yq -r '.appVersion' charts/$CHART/Chart.yaml)
    echo $OLD_VERSION
    ```

2. Determine the next chart version based on the type of update in the
   EDB Postgres for Kubernetes (PG4K) release, following semantic versioning best practices.
   For reference, use `X.Y.Z` as the new version.

    ```bash
    NEW_VERSION="X.Y.Z"
    ```

3. Create a branch named `release/<chart>-vX.Y.Z`
    and switch to it

    ```bash
    git switch --create release/$CHART-v$NEW_VERSION
    ```

4. Update the `.version` in `charts/$CHART/Chart.yaml` to `"X.Y.Z"`

    ```bash
    sed -i -E "s/^version: \".*\"/version: \"$NEW_VERSION\"/" charts/$CHART/Chart.yaml
    ```

5. Update everything else as required, if releasing due to a new
    PG4K version being released, you might want to:

    1. Find the latest PG4K version by running:

        ```bash
        # LTS charts stay on the minor line already in Chart.yaml,
        # the regular chart takes the newest release
        case "$CHART" in
          *-lts-*) PG4K_LINE="$(echo $OLD_PG4K_VERSION | cut -d. -f1,2)." ;;
          *)       PG4K_LINE="" ;;
        esac
        NEW_PG4K_VERSION=$(
          gh api "https://api.github.com/repos/EnterpriseDB/cloud-native-postgres/tags" --paginate | \
          jq -r --arg line "$PG4K_LINE" \
            '[.[] | select(.name | test("^v[0-9]+\\.[0-9]+\\.[0-9]+$") and startswith("v" + $line))][0].name // empty | ltrimstr("v")')
        echo $NEW_PG4K_VERSION
        ```

        For an LTS chart, do **not** drop the line filter: without it the
        command returns the newest tag across all lines, which would
        silently jump the chart to a newer minor version and defeat the
        purpose of having a dedicated LTS chart.

    2. Update `.appVersion` in the `Chart.yaml` file

        ```bash
        sed -i -E "s/^appVersion: \".*\"/appVersion: \"$NEW_PG4K_VERSION\"/" \
          charts/$CHART/Chart.yaml
        ```

    3. Update `templates/crds/crds.yaml`,
        which can be built using
        [kustomize](https://kustomize.io/) from the [PG4K repo](https://github.com/EnterpriseDB/cloud-native-postgres)
        using kustomize [remoteBuild](https://github.com/kubernetes-sigs/kustomize/blob/master/examples/remoteBuild.md)
        running:

        ```bash
        echo '{{- if .Values.crds.create }}' > ./charts/$CHART/templates/crds/crds.yaml
        kustomize build https://github.com/EnterpriseDB/cloud-native-postgres/config/helm/\?ref\=v$NEW_PG4K_VERSION >> ./charts/$CHART/templates/crds/crds.yaml
        echo '{{- end }}' >> ./charts/$CHART/templates/crds/crds.yaml
        ```

    4. To update the files in the `templates` directory, you can diff the previous
        PG4K release YAML against the new one to find what should be updated. E.g.,

        ```bash
        vimdiff \
          "https://get.enterprisedb.io/pg4k/pg4k-${OLD_PG4K_VERSION}.yaml" \
          "https://get.enterprisedb.io/pg4k/pg4k-${NEW_PG4K_VERSION}.yaml"
        ```

        Or from the `cloudnative-pg` repo, with the desired release branch
        checked out:

        ```bash
        vimdiff pg4k-${OLD_PG4K_VERSION}.yaml pg4k-${NEW_PG4K_VERSION}.yaml
        ```

        Alternatively, diff the RBAC/manager/webhook manifests between the old and
        new PG4K version. The most reliable way is to check out the
        `EnterpriseDB/cloud-native-postgres` repo at both tags and run
        `kustomize build config/default` for each, then diff the two outputs
        and apply only the genuine upstream differences.

    5. Update `values.yaml` if needed

       NOTE: updating `values.yaml` just for the PG4K version is not necessary,
       as the value should default to the `appVersion` in `Chart.yaml`

6. Run `make docs schema` to regenerate the docs and the values schema as needed

    ```bash
    make docs schema
    ```

7. Commit and add the relevant information you wish in the commit message.

    ```bash
    git add -p .
    git commit -S -s -m "Release $CHART-v$NEW_VERSION" --edit
    ```

8. Push the new branch

    ```bash
    git push --set-upstream origin release/$CHART-v$NEW_VERSION
    ```

9. A PR named `Release <chart>-vX.Y.Z` should be
    automatically created
10. Wait for all the checks to pass
11. Two approvals are required to merge the PR.
    If you are a maintainer, you may approve the PR yourself and request an additional approval
    from another maintainer.
    Otherwise, request two approvals from maintainers.
12. Merge the PR squashing all commits and **taking care to keep the commit message to be
    `Release <chart>-vX.Y.Z`**
13. A release `<chart>-vX.Y.Z` should be automatically created by an action,
    which will then trigger the release action.
    Verify they both are successful.
14. Once done, you should be able to run:

    ```bash
    helm repo add edb https://enterprisedb.github.io/edb-postgres-for-kubernetes-charts
    helm repo update
    helm search repo edb
    ```

    and be able to see the new version `X.Y.Z` as `CHART VERSION` for the chart

## Releasing the `edb-postgres-distributed-for-kubernetes` chart

This section includes the release of `edb-postgres-distributed-for-kubernetes` and `edb-cloudnativepg-global-cluster` charts,
as they both target the same PG4K-PGD operator but different versions. The steps are the same for both charts, the only difference
is the name of the chart to be replaced accordingly.

To create a new release of the `edb-postgres-distributed-for-kubernetes` chart,
follow these steps:

1. Check the current chart version by inspecting the `version` field in
    `charts/edb-postgres-distributed-for-kubernetes/Chart.yaml`

    ```bash
    OLD_VERSION=$(yq -r '.version' charts/edb-postgres-distributed-for-kubernetes/Chart.yaml)
    OLD_PGD4K_VERSION=$(yq -r '.appVersion' charts/edb-postgres-distributed-for-kubernetes/Chart.yaml)
    echo $OLD_VERSION
    ```

2. Determine the next chart version based on the type of update in the
   EDB Postgres Distributed for Kubernetes (PGD4K) release, following semantic versioning best practices.
   For reference, use `X.Y.Z` as the new version.

    ```bash
    NEW_VERSION="X.Y.Z"
    ```

3. Create a branch named `release/edb-postgres-distributed-for-kubernetes-vX.Y.Z`
    and switch to it

    ```bash
    git switch --create release/edb-postgres-distributed-for-kubernetes-v$NEW_VERSION
    ```

4. Update the `.version` in `charts/edb-postgres-distributed-for-kubernetes/Chart.yaml` to `"X.Y.Z"`

    ```bash
    sed -i -E "s/^version: \"([0-9]+.?)+\"/version: \"$NEW_VERSION\"/" charts/edb-postgres-distributed-for-kubernetes/Chart.yaml
    ```

5. Update everything else as required, if releasing due to a new
    `edb-postgres-distributed-for-kubernetes` version being released, you might
    want to:

    1. Find out the correct release branch in pg4k-pgd repository, `edb-postgres-distributed-for-kubernetes` chart
    is for `release-1.x` branch, `edb-cloudnativepg-global-cluster` is for release in `release-2.x` branch of
    pg4k-pgd repository.

    2. Find the latest `edb-postgres-distributed-for-kubernetes` version by running:

        ```bash
        NEW_PGD4K_VERSION=$(
          gh api "https://api.github.com/repos/EnterpriseDB/pg4k-pgd/tags" | \
          jq -r '.[0].name | ltrimstr("v")')
        echo $NEW_PGD4K_VERSION
        ```

    3. Update `.appVersion` in [Chart.yaml](./charts/edb-postgres-distributed-for-kubernetes/Chart.yaml)
        file

        ```bash
        sed -i -E "s/^appVersion: \"([0-9]+.?)+\"/appVersion: \"$NEW_PGD4K_VERSION\"/" \
          charts/edb-postgres-distributed-for-kubernetes/Chart.yaml
        ```

    4. Update [crds.yaml](./charts/edb-postgres-distributed-for-kubernetes/templates/crds/crds.yaml),
        which can be built using
        [kustomize](https://kustomize.io/) from the [PGD4K repo](https://github.com/EnterpriseDB/pg4k-pgd)
        using kustomize [remoteBuild](https://github.com/kubernetes-sigs/kustomize/blob/master/examples/remoteBuild.md)
        running:

        ```bash
        echo '{{- if .Values.crds.create }}' > ./charts/edb-postgres-distributed-for-kubernetes/templates/crds/crds.yaml
        kustomize build https://github.com/EnterpriseDB/pg4k-pgd/config/helm/\?ref\=v$NEW_PGD4K_VERSION >> ./charts/edb-postgres-distributed-for-kubernetes/templates/crds/crds.yaml
        echo '{{- end }}' >> ./charts/edb-postgres-distributed-for-kubernetes/templates/crds/crds.yaml
        ```

    5. To update the files in the [templates](./charts/edb-postgres-distributed-for-kubernetes/templates) directory, you can diff the previous
        PGD4K release YAML against the new one to find what should be updated. E.g.,

        ```bash
        vimdiff \
          "https://get.enterprisedb.io/pg4k-pgd/pg4k-pgd-${OLD_PGD4K_VERSION}.yaml" \
          "https://get.enterprisedb.io/pg4k-pgd/pg4k-pgd-${NEW_PGD4K_VERSION}.yaml"
        ```

        Or from the `pg4k-pgd` repo, with the desired release branch
        checked out:

        ```bash
        vimdiff ./releases/pg4k-pgd-enterprise-${OLD_PGD4K_VERSION}.yaml ./releases/pg4k-pgd-enterprise-${NEW_PGD4K_VERSION}.yaml
        ```

    6. Update [values.yaml](./charts/edb-postgres-distributed-for-kubernetes/values.yaml) if needed

       NOTE: updating `values.yaml` just for the PGD4K version (`imageTag` attribute) is not
       necessary, as the value should default to the `appVersion` in `Chart.yaml`

    7. Update `pgdImageName` and `proxyImageName` defaults inside
        [values.yaml](./charts/edb-postgres-distributed-for-kubernetes/values.yaml)
        according to the default versions present in the release.

    8. Update dependent `cert-manager` version in
       [Chart.yaml](./charts/edb-postgres-distributed-for-kubernetes/Chart.yaml) if needed

    9. Update dependent `edb-postgres-for-kubernetes-lts-1-28` version in
       [Chart.yaml](./charts/edb-postgres-distributed-for-kubernetes/Chart.yaml) if needed

6. From here onward, you can follow the steps of [PG4K Release](#releasing-the-edb-postgres-for-kubernetes-and-edb-postgres-for-kubernetes-lts-charts),
   starting from step 6.

**IMPORTANT**: Take care to replace `edb-postgres-for-kubernetes` with
`edb-postgres-distributed-for-kubernetes` accordingly before executing the commands.
