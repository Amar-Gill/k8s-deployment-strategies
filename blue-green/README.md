# Blue Green Deployments

## Setup Deployments With Configmaps

Create a configmap for green web deployment.
```
kubectl create configmap green-web-cm --from-file green/index.html
```

You can view the content of the configmap with:
```
kubectl describe cm green-web-cm
```

Create the web server deployment that references `green-web-cm` as a configmap volume.
```
kubectl apply -f green/web-green-with-cm.yaml
```

Expose the deployment:
```
kubectl expose deployment green-web --type=NodePort
```

List minikube services to obtain URL.
```
minikube service list
```

Curl the URL or visit the URL in the browser to see html content:
```
curl <url>
```

Can conversely use the following commands to get minikube ip and service NodePort if URL not available:
```
minikube ip
kubectl get svc/green-web
curl <ip>:<node-port>
```

Perform the same steps now for blue web deployment under `blue/` directory.

## Setup Ingress

View Minikube addons with:
```
minikube addons list
```

By default ingress is disabled. Enable it with:
```
minikube addons enable ingress
```

Create the ingress resource
```
kubectl apply -f ingress-demo.yaml
```

Review the hosts and respective endpoints of the ingress resource
```
kubectl describe ingresses.networking.k8s.io ingress-demo
```

Set aliases to the blue.io and green.io paths to the minikube ip address. Make sure to specify the Minikube profile if not the default profile.
```
sudo bash -c "echo $(minikube ip -p minikube-multi-node) blue.io green.io >> /etc/hosts"
```

Now you can visit http://blue.io and http://green.io pages in your browser and see their respective html content.

## Setup Blue Green Deployment Strategy

Edit the `ingress-demo.yaml` file to use `stable-color.io` and `tested-color.io` as hosts for the blue and green deployments respectively.

Then replace the ingress resource:
```
kubectl replace --force -f ingress-demo.yaml
```

Add new aliases to the `/etc/hosts` file:
```
sudo bash -c "echo $(minikube ip -p minikube-multi-node) stable-color.io tested-color.io >> /etc/hosts"
```

Once the green deployment is considered stable, change the service name of the `stable-color.io` host to `green-web` and the service name of the `tested-color.io` host to `blue-web`.

And then force replace the ingress resource one last time. That results in the green-web deployment now receiving traffic to the `stable-color.io` endpoint.
