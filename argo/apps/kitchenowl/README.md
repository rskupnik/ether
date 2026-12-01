# KitchenOwl

Self-hosted shopping lists at https://shopping.myzopotamia.dev.

## Before deploying

1. Register an OIDC client in Pocket ID, using the KitchenOwl documentation for the required redirect URIs, scopes, and client authentication method.
2. Create a Kubernetes Secret named `kitchenowl-oidc` in the `kitchenowl` namespace with keys `client-id` and `client-secret`. Prefer sealing this secret and committing the SealedSecret manifest, as with other applications in this repository. Do not commit the plaintext secret.
3. Ensure the `kitchenowl` namespace and ArgoCD application are registered according to the repository's existing app-discovery conventions.
4. Configure Pangolin's public resource to forward `shopping.myzopotamia.dev` to the ingress/service, without an additional interactive login layer that would disrupt the native Android client.
5. Verify the upstream image tag, OIDC environment settings, and SQLite persistence path against the KitchenOwl release you deploy; the image currently uses a floating tag.

The deployment intentionally references a Secret rather than embedding credentials. It will not start until the Secret exists.
