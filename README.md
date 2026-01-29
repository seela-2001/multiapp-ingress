# Kubernetes Fanout Ingress Example

This project demonstrates how to set up a fanout Ingress on Kubernetes. A single Ingress resource is used to route traffic to multiple backend services based on the request's HTTP URI.

This example creates three different applications and services and then uses an Ingress to route traffic to them based on the path.

## Architecture

The project consists of the following components:

1.  **Three Backend Applications:**
    *   `app-1`: A Deployment running the `httpd:latest` image.
    *   `app-2`: A Deployment running the `gcr.io/google-samples/hello-app:1.0` image.
    *   `app-3`: A Deployment running the `gcr.io/google-samples/hello-app:2.0` image.

    Each deployment is configured with 3 replicas for high availability.

2.  **Three Services:**
    *   `app-1`: A `NodePort` service that exposes the `httpd` deployment on port 80.
    *   `app-2`: A `NodePort` service that exposes the `hello-app:1.0` deployment on port 8080.
    *   `app-3`: A `NodePort` service that exposes the `hello-app:2.0` deployment on port 8080.

3.  **One Ingress Resource:**
    *   An Ingress named `multiapp-ingress` that uses the `nginx` Ingress controller.
    *   It is configured to handle traffic for the host `foo.io`.
    *   It implements fanout routing rules:
        *   Traffic to `http://foo.io/` is routed to `app-1`.
        *   Traffic to `http://foo.io/app2` is routed to `app-2`.
        *   Traffic to `http://foo.io/app3` is routed to `app-3`.

## Prerequisites

*   A running Kubernetes cluster.
*   `kubectl` configured to communicate with your cluster.
*   An Ingress controller, such as NGINX Ingress Controller, installed in your cluster. The Ingress resource in this project specifies `ingressClassName: nginx`.

## Deployment

1.  **Clone the repository or ensure all the YAML files are in the current directory.**

2.  **Apply the application deployments and services:**

    ```bash
    kubectl apply -f app1_dep.yaml -f app1-svc.yaml
    kubectl apply -f app2_dep.yaml -f app2-svc.yaml
    kubectl apply -f app3_dep.yaml -f app3-svc.yaml
    ```

3.  **Deploy the Ingress resource:**

    ```bash
    kubectl apply -f fanout.yaml
    ```

## Accessing the Applications

To access the applications, you will need to get the external IP address of your Ingress controller and configure your local `/etc/hosts` file (or use DNS) to resolve `foo.io` to that IP.

1.  **Get the Ingress IP:**

    ```bash
    kubectl get ingress multiapp-ingress
    ```
    Look for the IP address in the `ADDRESS` column.

2.  **Test the routes:**

    *   **App 1:** `curl http://foo.io/`
    *   **App 2:** `curl http://foo.io/app2`
    *   **App 3:** `curl http://foo.io/app3`

## Cleanup

To remove all the resources created by this project, run the following commands:

```bash
kubectl delete -f fanout.yaml
kubectl delete -f app1_dep.yaml -f app1-svc.yaml
kubectl delete -f app2_dep.yaml -f app2-svc.yaml
kubectl delete -f app3_dep.yaml -f app3-svc.yaml
```