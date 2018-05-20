Here's where I've gotten; anyone who wants to pick up where I've dropped is welcome to do so, and I'll hopefully be filling this in as I have time.

## Env stuff

Start by getting minikube running: https://kubernetes.io/docs/tutorials/stateless-application/hello-minikube/

Then install the python k8s library: https://github.com/kubernetes-client/python/

## Creating a pod

Minikube needs to be running for this work.

Locally, you need to run `docker build -t beefore:v1 .` in the `beefore` directory in `comb/tasks` before running the python commands

```
from kubernetes import client, config
config.load_kube_config() #pulls from local ~/.kube, which minikube populates
v1=client.CoreV1Api()
pod=client.V1Pod()
pod.metadata=client.V1ObjectMeta(name="beefore")
container=client.V1Container(name="beefore")
container.image='beefore:v1'
container.name='beefore'
# Envvars go here, see below
spec=client.V1PodSpec(containers=[container])
pod.spec = spec
v1.create_namespaced_pod(namespace="default",body=pod)
```
You should now be able to see the pod in your Minikube dashboard, albeit with errors.

During the pod creation, we need to pass in a bunch of env vars to make the run.sh for the dockerfile actually run.
As best I can tell (haven't finished this yet), the way to do this is:
```
container.env = [list of vars where vars take the format of a dict like {'name': 'GITHUB_OWNER', 'value': 'pybee', 'value_from': None},...]
```
Once that's all going, the next part is getting log reporting.


