# k8s-deployment-safety-operator
A Go-based Kubernetes operator that enforces safety guarantees on Deployments by continuously reconciling declared policies - such as minimum replicas, health probes and resource limits - against the actual cluster state to prevent configuration drift and reduce production risk.
