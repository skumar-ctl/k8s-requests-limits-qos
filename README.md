# k8s-requests-limits-qos
Requests and limits along with QoS(Quality of Service) classes in Kubernetes

## QoS Classes

- Besteffort - Pod with no requests and limits & evict first is node faces resource crunch
- Burstable - Pod with requests and limits & evict after besteffort is node faces resource crunch
- Guaranteed - Pod with exact requests and limits & evict last

## Run

```markdown
```
kubectl create namespace demo-qos
kubectl apply -f besteffort-pod.yaml
kubectl apply -f burstable-pod.yaml
kubectl apply -f guaranteed-pod.yaml
kubectl apply -f limit-range.yaml
kubectl delete besteffort-pod -n demo-qos
kubectl apply -f besteffort-pod.yaml
```


