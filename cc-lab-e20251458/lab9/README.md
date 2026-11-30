# Cloud Lab 9 Submission — Amazon ECS

- **Student name:** La Vireak
- **Student ID:** e20251458
- **Learner Lab user name:** LA_VIREAK
- **Build environment used:** EC2 instance (`ecs-instance`, Amazon Linux 2023)
- **Date completed:** 2026-12-01

---

## 1. Image in ECR

![ECR repository with the latest image](images/01-ecr-image.png)

## 2. Target group health

![Two healthy targets](images/02-target-health.png)

## 3. ECS service

![ecs-demo-service with 2 running tasks](images/03-ecs-service.png)

## 4. Load balancer

![ecs-demo-alb details](images/04-load-balancer.png)

## 5–6. Application in two Availability Zones

![Zone us-east-1a](images/05-app-zone-a.png)

![Zone us-east-1b](images/06-app-zone-b.png)

## Application files

- [app/app.py](app/app.py)
- [app/Dockerfile](app/Dockerfile)

---

## Questions

1. Put these in the order they happen and say what each does: `docker push`, `docker build`, `docker login`, `docker tag`.

   1. `docker login` signs Docker in to my private ECR registry, using a temporary password from `aws ecr get-login-password`.
   2. `docker build` builds the image on the build machine from the `Dockerfile` and `app.py`.
   3. `docker tag` gives that image a second name that includes the ECR repository address.
   4. `docker push` uploads the tagged image to the repository.

   Login only has to happen before the push, so it can also come after the build.

2. What is the difference between the ECR **repository**, the ECS **task definition**, a **task** and the ECS **service**?

   The ECR repository stores the image. The task definition is the recipe for running it: image URI, CPU and memory, port and roles. A task is one running copy made from that recipe. The service keeps the number of tasks I ask for (2 here) running and registers them with the load balancer.

3. `ecs-task-sg` allows port 5000 only from `alb-sg`. What would happen if you opened `http://<task-public-IP>:5000` directly in your browser? Why is this rule safer than allowing port 5000 from anywhere?

   The request would time out. The task has a public IP, but `ecs-task-sg` only lets port 5000 in from resources that carry `alb-sg`, so traffic from my browser is dropped. This is safer than opening port 5000 to everyone because the only way to reach the app is through the load balancer. Nobody can go around it and hit a container directly.

4. Why must the target group use the target type **IP addresses** for Fargate tasks?

   A Fargate task has no EC2 instance that I own or can register. Each task gets its own network interface with a private IP address, so the load balancer has to send traffic to that IP. My two targets were IP addresses on port 5000, one in us-east-1a and one in us-east-1b.

5. Stop one of the two tasks in the console (optional). What does the service do, and why?

   I did not run this optional test. I expect the service to start a replacement task, because its desired count is 2 and only 1 would be running. The new task would be registered in the target group, and the stopped one removed.

## Problems and how I solved them (optional)

- Cloud9 failed with a permission error (`cloud9:DescribeEnvironmentMemberships` not allowed), so I built the image on an EC2 instance, as the lab suggests.
- `docker ps` gave `permission denied` right after I added `ec2-user` to the `docker` group. Reconnecting to the instance fixed it.
- The first ECR login did not work because the command was split in two. Running it as one line with the pipe fixed it.
- `docker push` failed with `name unknown` because I had not created the repository yet. I created `ecs-container-repo` and pushed again.
- My first service was named `ecs-demo-task` by mistake. I deleted it and created `ecs-demo-service`.

## AI note (optional)

An AI assistant noticed that the subnet picked by default when I launched the instance was `RDS-Pvt-subnet-1`, a private subnet left from an earlier lab, and told me to use the default public subnet. I checked the subnet name and address range in the console before changing it, and the instance could then be reached with EC2 Instance Connect.

## Clean up

- [x] ECS service and cluster deleted.
- [x] Load balancer and target group deleted.
- [x] Cloud9 environment (or EC2 build instance) deleted.
- [x] ECR repository deleted.
- [x] Security groups `ecs-task-sg` and `alb-sg` deleted.
