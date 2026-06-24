# Canary Deployments

Create the `blue-app` deployment which is an Nginx web server that serves static html content.

As an aside this deployment also demonstrates how to share a volume between containers in a deployment.

```
kubectl apply -f app-blue-shared-vol.yaml
```

**deployment.apps/blue-app created**

```
kubectl expose deployment blue-app --type=NodePort
```
**service/blue-app exposed**

Perform the same steps for the `app-green-shared-vol.yaml` file.

Run `minikube service list` to get the URLs for each service and test out the responses.

## Setting up Canary Deployments

First observe the two pods and their labels. The commands will look similar to the following:
```
kubectl describe pod/blue-app-6d599f88b8-gpj9x
kubectl describe pod/green-app-546476bb77-pb2cz
```

You will see that both pods share a common label `type=canary`.

Now we create a third service that will send traffic to both pod sets. The selector for the service is `type: canary`.

```
kubectl apply -f canary-svc.yaml
```
**service/canary created**

Obtain the service url from `minikube service list` and make a series of request. You will see alternating responses from the `blue-app` and `green-app`.

Next we can scale up the replicas for the blue-app deployment so it receives more requests.

```
kubectl scale deployment blue-app --replicas=5
```

Observe the deployment has 5 replicas compared to 1 for green-app.
```
kubectl get deployments
```

NAME        READY   UP-TO-DATE   AVAILABLE   AGE
blue-app    5/5     5            5           61m
green-app   1/1     1            1           37m

Sending a series of requests now again to the service will result in more responses from the blue-app.
