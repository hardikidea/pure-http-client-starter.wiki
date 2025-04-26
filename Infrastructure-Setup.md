
## 🏗 Infrastructure Setup

✅ Infrastructure is managed by Terraform.


## 📦 Environments

- `infra/dev/`
- `infra/stage/`
- `infra/prod/`

Each has:

- main.tf → AWS S3 Buckets
- backend.tf → Remote backend state (S3 + DynamoDB)
- variables.tf → Inputs
- terraform.tfvars → Values for each environment

---

## 🚀 Commands

✅ Dev Environment:

```bash
cd infra/dev
terraform init
terraform validate
terraform apply
```


```bash
make infra-dev
make infra-stage
make infra-prod
```