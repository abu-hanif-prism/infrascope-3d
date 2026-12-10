# InfraScope 3D: Live 3D Kubernetes Observatory

**Status:** planned. No application code yet.

**Tech:** Three.js WebGPU, TSL, Node.js, Prometheus

## Planned features

- [ ] Live 3D map of a Kubernetes cluster in WebGPU, with nodes, pods and services as instanced meshes
- [ ] Request traffic as GPU particles driven by a TSL compute shader
- [ ] Cluster state and Prometheus metrics streamed over WebSockets from a Node.js/TypeScript service
- [ ] Click a pod to open its Loki logs and Tempo trace
- [ ] Helm chart deployed by Argo CD with read-only RBAC
- [ ] WebGL2 fallback where WebGPU is missing
