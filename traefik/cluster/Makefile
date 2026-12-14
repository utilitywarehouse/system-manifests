# https://github.com/traefik/traefik-helm-chart/releases
.PHONY: localize-crds
localize-crds:
	kustomize localize "https://github.com/traefik/traefik-helm-chart//traefik/crds?ref=v39.0.8" crds # Traefik v3.6.13
	# Gateway API CRDs are installed separately, from upstream
	rm -f crds/traefik/crds/gateway-standard-install.yaml
	sed -i "/gateway-standard-install/d" crds/traefik/crds/kustomization.yaml
