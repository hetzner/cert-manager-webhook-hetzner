# Changelog

## [v0.10.0](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.10.0)

[Compare to previous version](https://github.com/hetzner/cert-manager-webhook-hetzner/compare/v0.9.1...v0.10.0)

### Features

- support cert-manager 1.22 ([d189f44](https://github.com/hetzner/cert-manager-webhook-hetzner/commit/d189f44e04764a638d0539076430b214b3d07ac4))
- support Kubernetes 1.37 ([d189f44](https://github.com/hetzner/cert-manager-webhook-hetzner/commit/d189f44e04764a638d0539076430b214b3d07ac4))

## [v0.9.1](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.9.1)

[Compare to previous version](https://github.com/hetzner/cert-manager-webhook-hetzner/compare/v0.9.0...v0.9.1)

### Bug Fixes

- update Go to mitigate CVE-2026-111943 (#258) ([21bfc6e](https://github.com/hetzner/cert-manager-webhook-hetzner/commit/21bfc6eac55c1478c7216ca5bab3e73437489b78))

## [v0.9.0](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.9.0)

[Compare to previous version](https://github.com/hetzner/cert-manager-webhook-hetzner/compare/v0.8.1...v0.9.0)

### Features

- **helm**: configurable probes and startup probe (#223) ([6934b5d](https://github.com/hetzner/cert-manager-webhook-hetzner/commit/6934b5d9cd35eb9c7bd29eb39e162dde48e52bf5))

## [v0.8.1](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.8.1)

[Compare to previous version](https://github.com/hetzner/cert-manager-webhook-hetzner/compare/v0.8.0...v0.8.1)

### Bug Fixes

- present idempotency by handling duplicate record value error (#214) ([71d5bcc](https://github.com/hetzner/cert-manager-webhook-hetzner/commit/71d5bcc9cbb6921e5aa7976596f5c671f9c35ddb))

## [v0.8.0](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.8.0)

### Features

- support cert-manager v1.21
- support Kubernetes v1.36

### Chores

- drop support for Kubernetes v1.32
- drop support for Kubernetes v1.33

## [v0.7.0](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.7.0)

### Features

- **helm**: configurable extra volume mounts (#152)
- configure hetzner token from file path (#156)
- **helm**: add priorityClassName to chart (#162)

## [v0.6.7](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.6.7)

### Bug Fixes

- handle ErrServerClosed gracefully (#131)

## [v0.6.6](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.6.6)

### Bug Fixes

- **helm**: change toYamlPretty to toYaml for wider compatibility (#113)

## [v0.6.5](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.6.5)

### Bug Fixes

- revert update kubernetes packages to v0.35.0 (#94) (#105)

## [v0.6.4](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.6.4)

### Bug Fixes

- add challenge details to log messages (#101)

## [v0.6.3](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.6.3)

### Bug Fixes

- set API http client timeout to 15s (#91)

## [v0.6.2](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.6.2)

### Bug Fixes

- limit failed api requests (#76)

## [v0.6.1](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.6.1)

### Bug Fixes

- **helm**: allow configuring pod labels and annotations (#70)

## [v0.6.0](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.6.0)

### Features

- **helm**: default to restricted security context (#59)

### Bug Fixes

- **ko**: use non-root user in container image (#57)

## [v0.5.0](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.5.0)

### Features

- **chart**: add possibility to configure deployments .spec.strategy (#52)
- **chart**: configure deployments metadata annotations and labels (#51)
- **chart**: add pod disruption budget (#53)

## [v0.4.0](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.4.0)

### New container image namespace

With this release, we moved our container image to [docker.io/hetzner/cert-manager-webhook-hetzner](https://hub.docker.com/r/hetzner/cert-manager-webhook-hetzner).

Users of the Helm chart need to take action if they have manually set the `image.repository` value.

```diff
 # ...
 image:
-  repository: docker.io/hetznercloud/cert-manager-webhook-hetzner
+  repository: docker.io/hetzner/cert-manager-webhook-hetzner
 # ...
```

Existing images in the old `hetznercloud` namespace will remain available, but new images will only be pushed to the new `hetzner` namespace.

### Features

- push image to hetzner docker namespace (#45)

## [v0.3.0](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.3.0)

### Features

- **helm**: configurable podSecurityContext and securityContext (#37)

## [v0.2.0](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.2.0)

### Default GroupName `acme.hetzner.com`

With this version we have changed the default `groupName` of the Helm chart to `acme.hetzner.com`. If you have prevously deployed the webhook according to our quickstart guide, you will not run into any issues when upgrading. If you want to update your existing webhook to the `acme.hetzner.com` `groupName` you have to specify the Helm value `groupName=acme.hetzner.com` during the upgrade and update your existing Issuers/ClusterIssuers accordingly.

### Features

- use default groupName acme.hetzner.com (#28)

## [v0.1.1](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.1.1)

### Bug Fixes

- do not use the latest container image tag (#18)

## [v0.1.0](https://github.com/hetzner/cert-manager-webhook-hetzner/releases/tag/v0.1.0)

This release introduces the new [cert-manager](https://cert-manager.io) webhook for Hetzner.

The webhook relies on the new [DNS API](https://docs.hetzner.cloud/reference/cloud#dns).

The DNS API is currently in **beta**, which will likely end on 10 November 2025. See the
[DNS Beta FAQ](https://docs.hetzner.com/networking/dns/faq/beta) for more details.

The webhook is currently experimental, breaking changes may occur within minor releases.

To get started, head to the [webhook documentation](https://github.com/hetzner/cert-manager-webhook-hetzner/blob/main/docs).

### Features

- new cert-manager webhook for Hetzner
