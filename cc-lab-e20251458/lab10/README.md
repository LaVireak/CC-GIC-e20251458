# Cloud Lab 10 Submission — Infrastructure as Code

- **Student name:** La Vireak
- **Student ID:** e20251458
- **Learner Lab user name:** LA_VIREAK
- **Where I ran Terraform** (Windows/WSL/macOS/Linux, Terraform version): WSL (Ubuntu 24.04), Terraform v1.17.2
- **Date completed:** 2026-12-01

---

## Part 10.1 — AWS CloudFormation

### Stack created

![Stack resources](images/01-cf-resources.png)

![Stack outputs](images/02-cf-outputs.png)

![First instance in the browser](images/03-cf-browser.png)

### Stack updated

![Resources after the update](images/04-cf-updated-resources.png)

![Outputs after the update](images/05-cf-updated-outputs.png)

![Second instance in the browser](images/06-cf-second-browser.png)

Templates: [original](cloudformation/CloudFormation_Lab_Template.yaml) · [updated](cloudformation/CloudFormation_Lab_Updated_Template.yaml)

---

## Part 10.2 — Terraform

### S3 bucket, object and policy

![terraform apply: bucket](images/07-tf-s3-apply.png)

![terraform apply: index.html](images/08-tf-object-apply.png)

![index.html in the bucket](images/09-tf-s3-ls.png)

![Bucket policy](images/10-tf-bucket-policy.png)

### Lambda function and function URL

![terraform apply: Lambda](images/11-tf-lambda-apply.png)

![function_url output](images/12-tf-function-url.png)

![Function URL in the browser](images/13-tf-function-url-browser.png)

### EC2 instance

![Security group port 3000](images/14-tf-security-group.png)

![public_ip output](images/15-tf-public-ip.png)

![React app](images/16-tf-react-app.png)

My Terraform code: [main.tf](terraform/main.tf) · [lambda.py](terraform/lambda.py) · [index.html](terraform/index.html)

---

## Questions

1. In the CloudFormation **Changeset preview** of the update, which resources were added, and was the first instance changed or replaced? How can you tell?

   The preview listed two additions, `SecondInstance` and `SecondSecurityGroup`. The first instance was to be modified, with Replacement shown as Conditional. It was not replaced: after the update its physical ID was still `i-058a5d85263a781e8`. Its public DNS name did change, from `ec2-34-227-29-38` to `ec2-52-202-85-87`, which suggests it was stopped and started.

2. To remove everything in Part 10.1 you deleted one stack. What is the advantage compared with deleting each resource in the console?

   Deleting the stack removes both instances and both security groups in one action, in an order that respects their dependencies. In the console I would have had to find each resource, delete them in the right order, and I could easily have left something running and using my budget.

3. Why did you run `terraform init` again before creating the Lambda function?

   The Lambda code added an `archive_file` data block, which needs the `archive` provider. That provider was not installed yet, and `terraform init` downloads it.

4. What is stored in `terraform.tfstate`, and why must it **not** be committed to Git?

   `terraform.tfstate` records the resources Terraform manages, with their IDs and attributes, so Terraform can compare my code with what exists. It must not be committed because it can hold sensitive values in plain text, and a copy in Git can go out of date and cause conflicts.

5. The `aws_s3_bucket_acl` block has a `depends_on`. What would go wrong without it?

   Terraform could try to set the ACL before the ownership controls and the public access settings were in place. A new bucket has ACLs disabled and public access blocked, so setting `public-read` at that moment would fail. `depends_on` makes Terraform finish those two blocks first.

6. Compare CloudFormation and Terraform: name one thing they have in common and one difference you noticed in this lab.

   Both describe infrastructure as code and can create or remove a whole set of resources from files. One difference: with CloudFormation I uploaded a YAML template in the console and AWS kept track of the stack. With Terraform I wrote HCL, ran commands on my own computer, and the state was a file on my machine.

## Problems and how I solved them (optional)

- `aws_s3_bucket` was denied. `terraform apply` failed with `AccessDenied` on `s3:GetBucketObjectLockConfiguration`, an explicit deny in a service control policy of the Learner Lab. Terraform makes that call right after creating a bucket. I changed `main.tf` so that Terraform creates the bucket through an `aws_cloudformation_stack` resource, and the other blocks use `local.bucket_name` and `local.bucket_arn` instead of `aws_s3_bucket.my_bucket`. I removed the half-made bucket from the state with `terraform state rm`.
- The first bucket stack rolled back with a validation failure, probably because the bucket from the failed attempt still existed. A later `apply` replaced the stack and worked.
- While installing Terraform, a long command broke in two when pasted and left a malformed apt source list. Rewriting the file with shorter lines fixed it.

## AI note (optional)

An AI assistant suggested creating the bucket through a CloudFormation stack inside Terraform to get around the denied call. I checked it by running `terraform apply`, seeing the stack and bucket created, and then looking at the object and bucket policy in the S3 console.

## Clean up

- [x] Stack `cf-lab-stack` deleted.
- [x] `terraform destroy` finished with *Destroy complete*.
