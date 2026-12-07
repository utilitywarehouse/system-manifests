# https://github.com/traefik/traefik-helm-chart/releases
.PHONY: localize-crds
localize-crds:
	kustomize localize "https://github.com/traefik/traefik-helm-chart//traefik/crds?ref=v39.0.8" crds # Traefik v3.6.13
	# The chart bundles an older Gateway API, so overwrite it with the upstream release
	curl -fsSLo crds/traefik/crds/gateway-standard-install.yaml https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/standard-install.yaml
