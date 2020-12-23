# Running Oddslingers with Kubernetes

## Documentation

Kubernetes is an open source platform for deploying and managing containerized applications. It is used by many companies around the world because it enables scaling services with ease.

Kubernetes is related to Docker but both are not the same. Docker is a container platform while kubernetes is an ecosystem for managing a cluster of Docker containers known as pods.

In the following example we are going to run Oddslingers in a kubernetes local cluster.

## Installation

There are many options to install kubernetes locally i.e ([minikube](https://kubernetes.io/docs/tutorials/hello-minikube/), [microk8s](https://microk8s.io/docs/)). You can pick your favourite depending on your OS and other requirements. For example, minikube can run in windows using virtualbox or microk8s can run in linux with a snap installation.

## Architecture

Before starting it is advised to read [[Layers of the Stack]] wiki page to get a grasp about Oddslingers services and technologies. Kubernetes shares with [[Docker-compose]] a lot of characteristics, including defining declaratively a set of resources as Docker containers. These resources can be managed with text manifests.

The following image shows a simplified architecture of the services and deployments required to set up Oddslingers stack:

[[/images/kubernetes/kubernetes.png|diagram]]

## Create configmaps

Kubernetes doesn't just use env files to set environment variables in the containers. This task requires defining resources called configmaps from the env files.

```bash
kubectl create configmap dot-env --from-env-file=/opt/oddslingers.poker/.env
kubectl create configmap secrets-env --from-env-file=/opt/oddslingers.poker/secrets.env
```

These resources "act" as env files in the [deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) and [services](https://kubernetes.io/docs/concepts/services-networking/service/) definition.

## Building and Pushing the Image

```bash
cd /opt/oddslingers.poker
docker build -t localhost:32000/oddslingers:django_base
```

For pushing the django image you should enable a registry service. If using microk8s it is possible to set up a local registry exposed in the port 32000 as follows:

```bash
microk8s enable registry
```

## Persistence Layer

In Kubernetes files can be stored in many services and technologies. For this installation tutorial we will use the local storage.

For this, it is necessary to create two kind of resources:
* [Persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistent-volumes)
* [Persistent volume claims](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims)

The first one directly defines a volume path in the local filesystem as follows:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv-core
  labels:
    type: local
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  claimRef:
    namespace: default
    name: local-pvc-core
  hostPath:                                    #This option define the local path for the volume
    path: /opt/oddslingers.poker/core
```

The second one defines the claim (or request) for storage in kubernetes. These resources will be mapped to a deployment later.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: local-pvc-core
  labels:
    app: oddslingers
spec:
  accessModes:
    - ReadWriteOnce                        # You can set this option in R or RW modes
  resources:
    requests:
     storage: 1Gi
```

Oddslingers project includes next pv and pvc resources:

**PV**
* local-pv-core
* local-pv-certs
* local-pv-nginx
* local-pv-postgres
* local-pv-redis
* local-pv-yacron
* local-pv-data
* local-pv-env 

**PVC**
* local-pvc-core
* local-pvc-certs
* local-pvc-nginx
* local-pvc-postgres
* local-pvc-redis
* local-pvc-yacron
* local-pvc-data
* local-pvc-env

To apply these manifests you can use the following commands:

```bash
kubectl -f /opt/oddslingers.poker/k8s/pv-local.yml apply
kubectl -f /opt/oddslingers.poker/k8s/pvc-local.yml apply
```

## Deployments

In Kubernetes a deployment acts as a resource that helps scaling the services easily. This kind of resource encapsulates other components like [Pods ](https://kubernetes.io/docs/concepts/workloads/pods/pod/) and [ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/). Basically, when you command to scale a deployment the ReplicaSet creates or destroys Pods, the deploy sets the images and the configurations for the Pods. In the project there are included the definitions for:

* deployment-django.yml
* deployment-dramatiq.yml
* deployment-nginx.yml
* deployment-postgres.yml
* deployment-redis.yml
* deployment-yacron.yml

Usually the deployments run in the background and they can be exposed through services resources.

A deployment file example:

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:                           # metadata define aspects like the name of the resource
  name: deployment-postgres
  labels:
    app: oddslingers
spec:
  selector:    
    matchLabels:                    # matchLabels are used to link the deployment with services
      app: oddslingers              # In this case it uses application and tier (these are customs fields)
      tier: postgres                # You can use tags according to your necesities
  strategy:
    type: Recreate                  # This set the method to replace the pods when they are updated
  template:                         
    metadata:
      labels:
        app: oddslingers
        tier: postgres
    spec:
      containers:
      - image: postgres:12-alpine   # The image name
        name: postgres
        envFrom:
        - configMapRef:             # This sets the envs files that were migrated to configMaps
           name: dot-env
        - configMapRef:
           name: secrets-env
        ports:            
        - containerPort: 5432
          name: postgres
        volumeMounts:
        - name: postgres-storage    # Mount the volumes in the containers
          mountPath: /var/lib/postgresql/data
      volumes:
      - name: postgres-storage
        persistentVolumeClaim:
          claimName: local-pvc-postgres
```

To apply these manifests, use these commands:

```bash
kubectl -f deployment-django.yml apply
kubectl -f deployment-dramatiq.yml apply
kubectl -f deployment-nginx.yml apply
kubectl -f deployment-postgres.yml apply
kubectl -f deployment-redis.yml apply
kubectl -f deployment-yacron.yml apply
```

# Services

[Services](https://kubernetes.io/docs/concepts/services-networking/service/) are used to expose the pod ports as network services. Only the services that are shared with other applications or layers should be exposed.

For this reason there is a service for each deployment except for dramatiq and yacron because those work as task workers.

For exposing the service's ports the core DNS should be active in your cluster. This will allow to find the services by name. In a microk8s installation you can use this command for enabling it:

```bash
microk8s enable dns
```

For Oddslingers, the services exposed are:

* service-django.yml
* service-nginx.yml
* service-postgres.yml
* service-redis.yml

An example of a service definition is:

```yaml
apiVersion: v1
kind: Service                      
metadata:
  name: nginx
  labels:
    app: oddslingers
spec:
  ports:
    - name: http                   # Ports exposed 
      port: 80
    - name: https
      port: 443
  selector:
    app: oddslingers               # These tags are used to link this service with the deployments.
    tier: nginx
  type: NodePort
```

To apply these manifests, use these commands:
```bash
kubectl -f service-django.yml apply
kubectl -f service-nginx.yml apply
kubectl -f service-postgres.yml apply
kubectl -f service-redis.yml apply
```