1. main components:
- pod
- service
- ingress
- deployment
- statefulset
- daemonset

2. k8s: container orchestration tool, developed by google

3. for stateful apps --> statefulset is used (like mysql, elastic)
4. for stateless apps --> deployment is used

5. service component has three types
5. service component has static ip address and it's state is independent of pods.
6. pod is ephemeral component

7. `Etcd` holds the current status of any k8s component

---

## YAML: Multiline Strings

YAML provides two operators for writing multiline strings:

### 1. Literal Block Scalar (`|`)

- Preserves line breaks (`\n`) in the string.
- Each line remains a separate line.

**Example:**

```yaml
command:
  - sh
  - -c
  - |
    echo "Hello"
    echo "World"
```

The resulting string is:

```bash
echo "Hello"
echo "World"
```

**Output:**
```text
Hello
World
```

### 2. Folded Block Scalar (`>`)

- Folds most line breaks into spaces.
- The resulting string is treated as a single line, except for blank lines and certain indentation cases.

**Example:**

```yaml
message: >
  Hello
  World
```

The resulting string is:

```text
Hello World
```

### Comparison

| Operator | Name | Behavior |
|---|---|---|
| `|` | Literal block scalar | Preserves line breaks |
| `>` | Folded block scalar | Converts most line breaks into spaces |

### Docker Compose Example

```yaml
services:
  app:
    image: alpine
    command:
      - sh
      - -c
      - |
        echo "Starting app..."
        sleep 5
        echo "App finished."
```

Here, `|` preserves the newlines between shell commands, allowing the shell to execute them as separate commands.

### Important Notes

- Both `|` and `>` introduce multiline strings.
- `|` preserves line breaks; `>` folds most line breaks into spaces.
- Neither operator automatically executes commands. The meaning depends on where the string is used.
- These operators are useful for multiline shell scripts, configuration values, and text blocks.

---

### `kubectl get pod -A -o wide`
shows all pods across all namespaces with with extended output

---

### `kubectl get node -o wide`
shows all nodes with extended output

---
### DaemonSet
A DaemonSet ensures that a copy of a Pod runs on every eligible Node in a Kubernetes cluster. It is commonly used for logging, monitoring, and node-level services.

---

`kubectl get service <service_name>`


`kubectl get service <service_name> -o yaml`
prints full config of given service in default namespace

`kubectl describe <resource_type> <service_name`
shows the details of the component

e.g.

`kubectl describe service nginx-servic`
`kubectl describe deployment nginx-deployment`


`kubectl get svc -l app=nginx`
shows all services with label of "app=nginx"


`kubectl get pod -l app=nginx`
shows all pods with label of "app=nginx"

`kubectl logs -l app=nginx`
shows logs for all pods with given label


#### to show labels
`kubectl get pod --show-label`
`kubectl get svc --show-label`

---

when the service is connected to pods, then another component will be created which is \
`endpoint` component and we can list all of them by this command:

`kubectl get ep`

this is one way to check your service has right endpoint in the cluster.

---

`service` component is not a process on specific node in the cluster.\
it is a virtaul IP which is accesible throughout the cluster.

---


to scale up/down in terminal:
`kubectl scale deployment nginx-deployment.yml --replicas=4`

to save all changes use `--record` flag like so:
`kubectl scale deployment nginx-deployment.yml --replicas=4 --record`

and to check history of all changes made in terminal without changing the config file of deployment:
`kubectl rollout history deployment nginx-deployment`

---



`kubectl get all`
shows all resources in default namespace

---

to check the config file of specific component in the cluster \
there is two ways:

1. `kubectl get svc nginx-servic -o yaml`
2. `kubectl edit svc nginx-service`

---

enterting to a pod in k8s:
`kubectl exec -it <pod_name> -- bash`

---

`nameserver` specifies the IP address of the DNS server used for domain name resolution.
in each pod in this file: `cat /etc/resolv.conf` each line which starts with "nameserver" \
shows the IP address of dns server.


in k8s cluster, the `coreDNS` is a service which acts as dns server.

---

there is two types of commands:
  - imperative
  - declarative


`kubectl create service clusterip test-svc --tcp=80:80` ==> it is an imperative command
but creating a config file to run to create new service ==> it is declarative command


by help of imperative commands, we could have a scafold to use in declarative commands. how? like so:

sample 1:
`kubectl create service clusterip test-svc --tcp=80:80 --dry-run=client -o yaml > my-svc.yaml` 

 - --dry-run=client  === do not try to create the service, this command is just for peview
 - -o yaml  ===  output as yaml
 - > my-svc.yaml === save the output in this file


sample 2:
`kubectl create deployment my-deployment --image=nginx --port=80 --replica=3 --dry-run=client -o yaml > my-deployment.yml`

---

to run a pod by use of `kubectl`, use this command:
`kubectl run my-pod --image=nginx --labels="app=nginx,env=prod"`

how to create a config file from kubectl command for creating a new pod:
`kubectl run my-pod --image=nginx --labels="app=nginx,env=prod" --dry-run=client -o yaml > my-pod.yml`

---

all types of service in k8s:
  - clusterIP: internal service
  - NodePort: external service
  - LoadBalancer
  - Ingress


*** `clusterIP` is default type, and if we do not specify the type of service \
                in configuration file, the type will be clusterIP
    
    ![clip](image.png)


the `NodePort` opens a port on each worker node on each cluster, to make the service accessible from outside.

note: when a service is of type "NodePort", it needs three ports to configure in configuration file:
![nodeport](image-1.png)


note: when using service of type: loadbalancer
all other types including: NodePort and ClusterIP actually exists in lower layers:
![loadbalancer-svc](image-2.png)

loadbalancer is created outside of cluster. 
loadbalancer is created by cloud providers, which offers kubernetes managed services.

---

HEML: package manager for kubernetes ===> HELM is the best way to find, share and use  software \
built for kubernetes

---

to have ingress config file ready:

```
kubectl create ingress my-app-ingress --rule=host/path=service:port --dry-run=client -o yml > my-ingress.yml

```

*** `ingress` is a namespaced resource

*** `ingress` component is in the same namespace as our internal service
---

to read the config of an ingress component in a human readable way:

```
kubectl describe ingress my-app-ingress
```

### to create serviceAccount:

```
kubectl create serviceaccount jenkins --dry-run=client -o yaml > jenkins-sa.yaml
```


---

### to decode a base64 code in unix terminal:

`echo <base64 token> | base64 --decode

---













