Service mesh is an infrastucture layer that provides features like:
- metrics / tracing collection
- retries
- circuit breaking
- authentication between inner services, access control
There are the following known implementations of service mesh:
- Istio
- Linkerd
- Maesh
- Consul Connect
Istio and Linkerd are implemented with sidecars.  Traefic mesh use one common proxy per node.
Istio and Linkerd don't provide service discovery by themselves. Instead, they integrate with the underlying platform's service discovery mechanism (typically Kubernetes).