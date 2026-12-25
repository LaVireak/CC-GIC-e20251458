# Submission — Kubernetes and Amazon EKS

- **Student name:** La Vireak
- **Student ID:** e20251458
- **Learner Lab user name:** LA_VIREAK
- **Date completed:** 2026-12-25

---

# Part 1 — Kubernetes on my computer

## 1. Local cluster

![Docker Desktop with tickets-web, 3/3 pods](images/01-local-cluster.png)

## 2. Version 1 in the browser

![Campus Tickets v1 with my student ID](images/02-local-v1.png)

## 3. Self-healing

![The deleted pod and its replacement](images/03-self-healing.png)

## 4. Version 2 in the browser

![Campus Tickets v2 with my student ID](images/04-local-v2.png)

# Part 2 — Amazon EKS

## 5. EKS cluster

![tickets-eks, Active](images/05-eks-cluster.png)

## 6. Image in ECR

![ECR repository tickets-web with the image v2](images/06-ecr-image.png)

## 7. Nodes

![Two nodes, Ready](images/07-eks-nodes.png)

## 8. Application on AWS

- **Web address:** `http://aab5d1ee993e246d19793cafe38e93bc-82330393.us-east-1.elb.amazonaws.com:8080`
- **Tested by:** team 16 (Room 20), 7 of 7 tests passed. The tests ran on a second cluster at `http://a4943683ffaa24aa491aa153422a6dd9-1343063587.us-east-1.elb.amazonaws.com:8080`. The web address above and screenshot 08 belong to the first cluster.

![The load balancer with the DNS name of my web address](images/08-load-balancer.png)

## 9. High availability

![The pods before and after the node was drained](images/09-node-drain.png)

## Files

- [app/default.conf.template](app/default.conf.template)
- [app/Dockerfile](app/Dockerfile)
- [k8s/deployment.yaml](k8s/deployment.yaml)
- [k8s/service.yaml](k8s/service.yaml)

---

## Questions

1. You deleted a pod and a new one appeared. Which Kubernetes object made that happen, and how did it know that a pod was missing?

   **Answer:** The Deployment did it, through the ReplicaSet it creates. The ReplicaSet keeps watching the pods that carry the label `app: tickets-web`. When I deleted one, it counted two pods where the file asks for three, so it started a new one.

2. You scaled to five pods, but after you applied version 2 there were three. Why? What should you change to keep five?

   **Answer:** `kubectl apply` makes the cluster match the file, and the file still said `replicas: 3`. The `kubectl scale` command changed only the live cluster, so the next apply reset it. To keep five pods I would change `replicas` to 5 in `deployment.yaml`.

3. The site kept answering during the update to version 2. Explain the part of the `readinessProbe` in this.

   **Answer:** A new pod gets traffic only after `/whoami` answers. During the update the old pods kept serving requests until the new pod passed the probe, and only then did Kubernetes remove an old one.

4. `service.yaml` is the same file in both parts. What did it create on your computer, and what did it create on AWS?

   **Answer:** On my computer, `type: LoadBalancer` gave me `localhost:8080` through Docker Desktop. On AWS, the same file made an Elastic Load Balancer, and its DNS name (ending in `.elb.amazonaws.com`) appeared as the `EXTERNAL-IP`.

5. Compare EKS with the ECS service on Fargate from Lab 9. Name one thing you had to manage in this lab that Fargate managed for you, and one advantage of using Kubernetes.

   **Answer:** On EKS I had to create the node group myself: pick `t3.medium`, set the size to 2 and choose the node role. I also had to connect `kubectl` to the cluster. With Fargate in Lab 9, AWS ran the servers for me. The advantage of Kubernetes is that the same two YAML files ran unchanged on my laptop and on AWS, and it replaced pods and moved them off a drained node without my help.

## Problems and how I solved them (optional)

- I ran the `git add` and `git commit` commands inside CloudShell first, so they failed with "No such file or directory". They belong in Git Bash on my PC. After I pushed from there, `git clone` worked in CloudShell.
- My first `REPO=$(...)` command broke when it wrapped onto two lines. I ran `echo $REPO` to confirm the value and retyped the command as one line.
- I ran the first `kubectl drain` in Git Bash, which was still pointed at the local `docker-desktop` cluster, and got "nodes not found". I repeated it in CloudShell, where `kubectl` points at EKS.
- The live tests in the room need a running cluster, and I had already cleaned up. I rebuilt the cluster, the node group and the ECR image, deployed with my team code `T16-9WH9`, passed all seven tests, then cleaned up again.
- The drain printed "Cannot evict pod as it would violate the pod's disruption budget" for the `metrics-server` pod. It retried by itself and finished with `drained`.

## AI note (optional)

My AI assistant told me that the node group page was not enough for screenshot 07 and that I needed the Compute tab with the two nodes marked Ready. I compared this with the screenshot table in the instructions, then took the screenshot again from the node list.

## Clean up

- [x] Application deleted with `kubectl delete -f k8s/`, and the load balancer is gone.
- [x] Node group `tickets-nodes` deleted, then cluster `tickets-eks` deleted.
- [x] ECR repository `tickets-web` deleted.
- [x] No EC2 instance is running.
- [x] Local application deleted and the Docker Desktop cluster stopped.
