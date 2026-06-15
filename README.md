# softsyssolutions/charts

Helm chart mirror for the Industria Elearning (IE) Moodle fleet, served via
`raw.githubusercontent.com/softsyssolutions/charts/main/bitnami`.

Self-owned replacement for the legacy `industriaelearning/charts` dependency
(removes the last external single-point-of-failure for the IE ArgoCD fleet).

## Charts

| Chart | Version | appVersion | Used by |
|-------|---------|------------|---------|
| moodle | 14.3.13 | 4.1.2 (image runs 4.1.11) | britanico |
| moodle | 17.0.0 | 4.2.1 | IE fleet (asoban, brighton, edunow, gleeds, komcapwp, mali-ie, moot, newhorizons, untrm, untrm-posgrado, uricardopalma) |

`.tgz` files are byte-identical to the ones the fleet runs today (verified by sha256).
The `index.yaml` is regenerated with correct digests.

## Add the repo

```
helm repo add sss-charts https://raw.githubusercontent.com/softsyssolutions/charts/main/bitnami
```
