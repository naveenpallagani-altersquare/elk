kind create cluster --name elk --config kind-config.yaml

kubectl create namespace logging

kubectl apply -f elasticsearch/
kubectl apply -f kibana/
kubectl apply -f logstash/
kubectl apply -f filebeat/


<!-- get pods -->
kubectl get pods -n logging
kubectl get pods -n kube-system


<!-- kibana port forward -->
kubectl port-forward svc/kibana -n logging 5601:5601


<!-- checking -->
kubectl logs -n kube-system -l k8s-app=filebeat
kubectl logs -n logging deployment/logstash