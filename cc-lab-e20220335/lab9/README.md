# Cloud Lab 9 Submission — Amazon ECS

- **Student name:** Chea Chanminea
- **Student ID:** e20220335
- **Learner Lab user name:** voclabs/user5619252=CHEA_CHANMINEA
- **Build environment used:** Cloud9 / EC2 instance
- **Date completed:** 30/12/2026

---

## 1. Image in ECR

![ECR repository with the latest image](images/01-ecr-image1.png)
![ECR repository with the latest image](images/01-ecr-image2.png)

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

    Answer: The Docker commands happen in this order:
    
    - `docker login`: Logs Docker into AWS ECR using temporary credentials.
    - `docker build`: Builds a Docker image from the Dockerfile and application files.
    - `docker tag`: Gives the image the ECR repository name and a tag, usually latest.
    - `docker push`: Uploads the tagged image to the ECR repository.

2. What is the difference between the ECR **repository**, the ECS **task definition**, a **task** and the ECS **service**?

    Answer: The difference between the ECR **repository**, the ECS **task definition**, a **task** and the ECS **service**:
    - **Task definition**: A configuration that describes how to run the container, including the image, CPU, memory, port, and network settings.
    - **Task**: A running instance of the task definition. Each task runs one or more containers.
    - **Service**: Keeps the required number of tasks running and replaces tasks that stop or fail.

3. `ecs-task-sg` allows port 5000 only from `alb-sg`. What would happen if you opened `http://<task-public-IP>:5000` directly in your browser? Why is this rule safer than allowing port 5000 from anywhere?

    Answer: The browser request would normally be blocked or time out because the task security group accepts port `5000` only from the load balancer security group. This connection is blocked even if the task has a public IP. This rule is safer because users must enter through the load balancer instead of contacting every task directly. It also prevents the public from scanning or directly reaching backend containers.

4. Why must the target group use the target type **IP addresses** for Fargate tasks?

    Answer: Fargate tasks use the `awsvpc` network mode, so each task receives its own elastic network interface and private IP address. Therefore, the target group must register tasks by IP address rather than by EC2 instance ID.

5. Stop one of the two tasks in the console (optional). What does the service do, and why?

    Answer: If I stop one task, the ECS service detects that fewer tasks are running than requested. It then starts a replacement task using the task definition. This keeps the application available and maintains the configured number of tasks.

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- ✅ ECS service and cluster deleted.
- ✅ Load balancer and target group deleted.
- ✅ Cloud9 environment (or EC2 build instance) deleted.
- ✅ ECR repository deleted.
- ✅ Security groups `ecs-task-sg` and `alb-sg` deleted.
