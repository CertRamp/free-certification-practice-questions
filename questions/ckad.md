# Certified Kubernetes Application Developer: free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/ckad/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/ckad/

---

## Question 1

A task must run a backup container every night at 2:00. Which resource fits?

- **A.** Deployment
- **B.** DaemonSet
- **C.** CronJob
- **D.** Service

<details>
<summary>Show answer</summary>

**Answer: C.** Schedule format: "0 2 * * *".

- A: Deployments keep Pods running continuously.
- B: DaemonSets run one Pod per node.
- C: Correct. CronJobs run Jobs on a schedule.
- D: Services expose Pods on the network.

</details>

## Question 2

A Pod must wait until a database is reachable before the main container starts. Which pattern fits?

- **A.** A larger memory limit
- **B.** A second replica
- **C.** A NodePort Service
- **D.** An init container that checks the database and exits when it is ready

<details>
<summary>Show answer</summary>

**Answer: D.** Readiness probes control traffic, not startup order.

- A: Limits do not affect start order.
- B: Replicas do not change start order.
- C: Services do not control startup order.
- D: Correct. Init containers run to completion before app containers start.

</details>

## Question 3

After updating a Deployment's image, the new Pods crash. How can you return to the previous version quickly?

- **A.** Delete the namespace
- **B.** kubectl rollout undo deployment/<name>
- **C.** kubectl scale --replicas=0
- **D.** Restart the node

<details>
<summary>Show answer</summary>

**Answer: B.** kubectl rollout history shows revisions.

- A: This removes everything.
- B: Correct. It rolls back to the previous revision.
- C: This stops the app.
- D: This does not change the image.

</details>

## Question 4

Which command installs a Helm chart as a release named web?

- **A.** helm install web <chart>
- **B.** kubectl helm web
- **C.** helm delete web
- **D.** kubectl apply -f helm

<details>
<summary>Show answer</summary>

**Answer: A.** helm upgrade --install works for install-or-upgrade.

- A: Correct. helm install creates a release from a chart.
- B: This is not a valid command.
- C: This removes a release.
- D: This does not install a chart.

</details>

## Question 5

A container sometimes hangs and stops responding, but the process keeps running. What makes Kubernetes restart it automatically?

- **A.** A readiness probe
- **B.** A ConfigMap
- **C.** A NetworkPolicy
- **D.** A liveness probe

<details>
<summary>Show answer</summary>

**Answer: D.** Startup probes help slow-starting apps avoid premature restarts.

- A: Readiness removes the Pod from Service endpoints but does not restart it.
- B: ConfigMaps store configuration.
- C: NetworkPolicies control traffic.
- D: Correct. A failing liveness probe causes a container restart.

</details>

## Question 6

How do you view logs of the previous, crashed instance of a container?

- **A.** kubectl logs <pod> --previous
- **B.** kubectl describe node
- **C.** kubectl get svc
- **D.** kubectl delete pod

<details>
<summary>Show answer</summary>

**Answer: A.** Use -c <container> for multi-container Pods.

- A: Correct. --previous shows logs from the last terminated container.
- B: This shows node details.
- C: This lists Services.
- D: This deletes the Pod.

</details>

## Question 7

An application needs a database password as an environment variable without storing it in the Pod manifest in plain text. What should you use?

- **A.** A label
- **B.** An annotation with the password
- **C.** A Secret referenced with valueFrom.secretKeyRef
- **D.** The container image name

<details>
<summary>Show answer</summary>

**Answer: C.** Secrets are base64-encoded by default; enable encryption at rest for stronger protection.

- A: Labels are metadata for selection.
- B: Annotations are visible metadata.
- C: Correct. Secrets keep sensitive data out of the manifest.
- D: Images should not contain secrets.

</details>

## Question 8

A container must not run as root. Where do you configure this?

- **A.** In the Service spec
- **B.** In a securityContext with runAsNonRoot: true and runAsUser
- **C.** In a ConfigMap
- **D.** In the Ingress

<details>
<summary>Show answer</summary>

**Answer: B.** Also consider allowPrivilegeEscalation: false and readOnlyRootFilesystem.

- A: Services do not configure container users.
- B: Correct. securityContext controls user and privilege settings.
- C: ConfigMaps hold configuration data.
- D: Ingress handles HTTP routing.

</details>

## Question 9

Pods in a namespace keep consuming too much CPU. How do you ensure each container gets sensible defaults if none are specified?

- **A.** A LimitRange in the namespace
- **B.** A NodePort
- **C.** A PersistentVolume
- **D.** A CronJob

<details>
<summary>Show answer</summary>

**Answer: A.** ResourceQuota limits the total for the namespace.

- A: Correct. LimitRange sets default requests and limits.
- B: NodePorts expose Services.
- C: PVs provide storage.
- D: CronJobs schedule work.

</details>

## Question 10

Which Service type exposes Pods only inside the cluster with a stable virtual IP?

- **A.** NodePort
- **B.** LoadBalancer
- **C.** ExternalName
- **D.** ClusterIP

<details>
<summary>Show answer</summary>

**Answer: D.** Selectors must match Pod labels for endpoints to appear.

- A: NodePort also exposes a port on each node.
- B: LoadBalancer exposes externally.
- C: ExternalName maps to a DNS name.
- D: Correct. ClusterIP is internal and the default type.

</details>

## Question 11

A Service has no endpoints, although Pods are running. What is the most likely cause?

- **A.** The cluster has too many nodes
- **B.** The Service selector does not match the Pod labels
- **C.** The Pods have resource limits
- **D.** The namespace has a LimitRange

<details>
<summary>Show answer</summary>

**Answer: B.** Also check readiness probes, because unready Pods are not added as endpoints.

- A: Node count does not remove endpoints.
- B: Correct. Endpoints are created only for Pods matching the selector.
- C: Limits do not affect endpoints.
- D: LimitRange does not affect endpoints.

</details>

## Question 12

Only Pods labeled app=frontend may connect to Pods labeled app=api on port 8080. What should you create?

- **A.** An Ingress
- **B.** A ConfigMap
- **C.** A NetworkPolicy selecting app=api with an ingress rule from app=frontend on port 8080
- **D.** A ServiceAccount

<details>
<summary>Show answer</summary>

**Answer: C.** The cluster's network plugin must support NetworkPolicies.

- A: Ingress routes external HTTP traffic.
- B: ConfigMaps hold configuration.
- C: Correct. NetworkPolicies restrict Pod traffic.
- D: ServiceAccounts provide Pod identity.

</details>

