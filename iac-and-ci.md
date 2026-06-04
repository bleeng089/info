# Infrastructure as Code & CI/CD — Learning Resources

Terraform for provisioning, Jenkins / GitHub Actions / GitLab CI for the
pipelines that run it. These two topics are inseparable in practice — the
pipeline *is* how your infrastructure changes — so they share a file.

## Where to Start

If you're new: start by writing Terraform locally against a free-tier cloud
account, applying with `terraform apply` from your laptop. Only once you
understand state, modules, and providers should you wire it into CI. People
who skip step one end up debugging pipeline failures that are really
Terraform misunderstandings.

1. Write a tiny module (one VPC, one bucket, one IAM role). Run `init`,
   `plan`, `apply`, `destroy` until they're muscle memory.
2. Move state to a remote backend (S3+DynamoDB or GCS) and feel the locking
   semantics.
3. Then put it behind a pipeline.

---

## Terraform / IaC

### Official Documentation
- [Terraform docs](https://developer.hashicorp.com/terraform/docs)
- [Terraform Registry](https://registry.terraform.io/) — providers and community modules
- [Terraform Language reference](https://developer.hashicorp.com/terraform/language)
- [AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Google provider](https://registry.terraform.io/providers/hashicorp/google/latest/docs)
- [HashiCorp Learn — Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials)

### Core Concepts to Internalize
- **State** — `terraform.tfstate` is the source of truth Terraform compares against reality. Where it lives, who can read it, and how it's locked are the three most important infra decisions you'll make.
- **Providers, resources, data sources** — what gets created vs. what gets read
- **Modules** — input variables, outputs, composition; root vs. child modules
- **Plan / apply lifecycle** — the diff is the contract; `-target` and `-replace` are escape hatches, not workflows
- **Workspaces** vs. directory-per-env (most teams converge on directory-per-env)
- **Backends** — S3+DynamoDB, GCS, Terraform Cloud, Azure Blob; locking semantics
- **Drift** — what happens when reality changes outside Terraform

### State Management (the part everyone gets wrong)
- [Remote state backends](https://developer.hashicorp.com/terraform/language/settings/backends/configuration)
- [State locking](https://developer.hashicorp.com/terraform/language/state/locking)
- Encrypt state at rest (it contains secrets — KMS keys, passwords, tokens)
- Restrict who can read the state bucket as tightly as you restrict prod
- Use `-refresh-only` plans to detect drift
- Never edit state by hand unless you've exported a backup and understand exactly what you're doing

### Modules & Project Structure
- [Standard module structure](https://developer.hashicorp.com/terraform/language/modules/develop/structure)
- [terraform-aws-modules](https://github.com/terraform-aws-modules) — high-quality reference modules
- [terraform-google-modules](https://github.com/terraform-google-modules)
- [Gruntwork's Terragrunt patterns](https://terragrunt.gruntwork.io/) — DRY across environments
- [Terraform Best Practices (Anton Babenko)](https://www.terraform-best-practices.com/)

### Security (the IaC-specific kind)
- [tfsec](https://github.com/aquasecurity/tfsec) (now folded into Trivy IaC)
- [Checkov](https://github.com/bridgecrewio/checkov) — Terraform, K8s, Dockerfile, CloudFormation
- [Terrascan](https://github.com/tenable/terrascan)
- [KICS](https://github.com/Checkmarx/kics)
- [OPA / Conftest](https://www.conftest.dev/) — custom policies in Rego
- [Sentinel](https://developer.hashicorp.com/sentinel) — HashiCorp's policy engine (Terraform Cloud/Enterprise)
- **Don't commit secrets to `.tf` files** — use the provider's secrets manager, SOPS-encrypted vars, or pipeline-injected env vars
- **Mark sensitive outputs** with `sensitive = true` so they don't appear in plan output
- **State is sensitive** — passwords, tokens, and private keys end up there in cleartext

### Testing & Validation
- [terraform validate / fmt](https://developer.hashicorp.com/terraform/cli/commands/validate)
- [Terratest](https://terratest.gruntwork.io/) — Go-based integration testing
- [terraform test](https://developer.hashicorp.com/terraform/language/tests) — native test framework (1.6+)
- [Kitchen-Terraform](https://github.com/newcontext-oss/kitchen-terraform)
- [pre-commit-terraform](https://github.com/antonbabenko/pre-commit-terraform) — fmt, validate, tflint, tfsec hooks
- [tflint](https://github.com/terraform-linters/tflint) — provider-specific linting

### OpenTofu and Alternatives
- [OpenTofu](https://opentofu.org/) — community fork of Terraform after the BSL relicense (Linux Foundation, drop-in replacement)
- [Pulumi](https://www.pulumi.com/) — real languages (TS/Python/Go) instead of HCL; same state-based model
- [AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/home.html) / [CDK for Terraform](https://developer.hashicorp.com/terraform/cdktf) / [Google Cloud Foundation Toolkit](https://cloud.google.com/foundation-toolkit)
- [Crossplane](https://www.crossplane.io/) — Kubernetes-native infrastructure control plane (declarative, continuous reconciliation, not plan/apply)
- [Ansible](https://docs.ansible.com/) — config management more than provisioning, but overlap exists

### Certifications
- **HashiCorp Certified: Terraform Associate (003)** — entry-level, mostly vocabulary and CLI familiarity
- (No higher-tier Terraform cert as of writing; cloud security certs cover the deeper applied skills)

### Books & Courses
- *Terraform: Up & Running* — Yevgeniy Brikman (the standard text)
- *Terraform in Action* — Scott Winkler
- [HashiCorp Learn](https://developer.hashicorp.com/terraform/tutorials) — free, well-paced
- [Gruntwork blog](https://blog.gruntwork.io/) — production patterns

### Blogs to Follow
- [Anton Babenko](https://medium.com/@anton.babenko) — maintainer of the AWS modules
- [Gruntwork blog](https://blog.gruntwork.io/)
- [HashiCorp blog — Terraform](https://www.hashicorp.com/blog/products/terraform)
- [tl;dr sec](https://tldrsec.com/) — IaC scanning coverage

---

## CI/CD — Cross-Platform Concepts

Before learning a specific CI tool, understand the model. The three covered
here all do the same things in different syntax: trigger on events, run
steps in containers/VMs/agents, share artifacts between jobs, expose
secrets via masked env vars or short-lived OIDC tokens.

### Universal Best Practices
- **Short-lived credentials over long-lived secrets** — use OIDC federation (AWS IAM Roles, GCP Workload Identity Federation) instead of stored access keys
- **Pin dependencies** — pin actions/plugins/images by SHA, not floating tags
- **Least privilege per job** — don't give every job admin; scope token permissions to what's actually needed
- **Build once, promote artifacts** — don't rebuild between dev → stage → prod
- **Cache deliberately** — caches are an attack surface; pinning the cache key matters
- **Treat the pipeline as code** — review pipeline changes the same as application code
- **Signed artifacts and provenance** — Sigstore/cosign, SLSA provenance attestations
- **Protected branches + required reviews** for anything that can change prod
- **Audit logs centralized** — pipelines are the new shells; capture what they did

### Pipeline Threat Model (read this before configuring anything)
- [SLSA framework](https://slsa.dev/) — supply chain integrity levels
- [OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/)
- [NIST SP 800-218 (SSDF)](https://csrc.nist.gov/publications/detail/sp/800-218/final) — Secure Software Development Framework
- [PoisonedPipelineExecution (PPE)](https://www.cidersecurity.io/blog/research/ppe-poisoned-pipeline-execution/) — Cider Security's seminal CI attack taxonomy
- Real-world incidents to read: SolarWinds (build-system compromise), Codecov bash uploader, PHP Git server, the 2024 GitHub Actions tj-actions/changed-files compromise

---

## Jenkins

### Official Documentation
- [Jenkins User Handbook](https://www.jenkins.io/doc/book/)
- [Pipeline syntax (Declarative + Scripted)](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Shared Libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/) — DRY across pipelines
- [Configuration as Code (JCasC) plugin](https://github.com/jenkinsci/configuration-as-code-plugin)

### Core Concepts
- **Controller vs. agents** — never run builds on the controller in production
- **Declarative vs. Scripted pipelines** — declarative is the default recommendation
- **Multibranch Pipeline** — auto-discover branches/PRs from SCM
- **Credentials binding** — `withCredentials` is the only sane way to surface secrets
- **Agents on ephemeral nodes** — Kubernetes plugin or EC2/GCE fleet; don't reuse build hosts

### Security
- [Jenkins Security Advisories](https://www.jenkins.io/security/advisories/) — historically heavy traffic; track them
- [Securing Jenkins](https://www.jenkins.io/doc/book/security/)
- **Disable the Script Console for non-admins** — it's RCE-as-a-feature
- **Lock down `/script` and `/scriptApproval`**
- **Don't expose the controller to the internet** — VPN or SSO proxy
- **Disable Anonymous read access** (the default in newer installs, but check)
- **Plugins are your biggest attack surface** — audit installed plugins, remove what you don't use, watch CVEs
- **Agent-to-controller security** — agents are not trusted; use the Agent-to-controller Access Control

### Common Pitfalls
- Long-lived AWS keys stored as Jenkins credentials → use [AWS Credentials plugin with IAM Roles for Service Accounts](https://plugins.jenkins.io/aws-credentials/) or IRSA on K8s
- Shared agents that build PRs from forks → trivially poisoned
- Plugin sprawl with no upgrade discipline

### Tools
- [Jenkins Configuration as Code (JCasC)](https://github.com/jenkinsci/configuration-as-code-plugin) — define the whole controller in YAML
- [Job DSL plugin](https://plugins.jenkins.io/job-dsl/)
- [Kubernetes plugin](https://plugins.jenkins.io/kubernetes/) — ephemeral pod agents

---

## GitHub Actions

### Official Documentation
- [GitHub Actions docs](https://docs.github.com/en/actions)
- [Workflow syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [Reusable workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows)
- [Composite actions](https://docs.github.com/en/actions/creating-actions/creating-a-composite-action)
- [Self-hosted runners](https://docs.github.com/en/actions/hosting-your-own-runners)

### Core Concepts
- **Workflows, jobs, steps, actions** — the four-level hierarchy
- **Reusable workflows vs. composite actions** — reusable workflows are full jobs you call; composite actions are step bundles you include
- **Runners** — `ubuntu-latest` (GitHub-hosted) vs. self-hosted; security characteristics differ wildly
- **Contexts and expressions** — `${{ github.* }}`, `${{ secrets.* }}`, `${{ env.* }}`; injection vector if used in `run:` without quoting
- **Environments** — for required reviewers, secret scoping, deploy gating

### Security (this is where most CI compromises happen now)
- [GitHub Actions Hardening Guide](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)
- [OpenID Connect to cloud providers](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect) — replace AWS/GCP keys with short-lived federated tokens
- **Pin actions by full SHA**, never `@v3` — `uses: actions/checkout@b4ffde6...` not `uses: actions/checkout@v4`
- **Set `permissions:` explicitly** — default to `permissions: read-all` or per-job, never inherit the broad default
- **Never use `pull_request_target` carelessly** — it gives forked PRs write tokens and is the most-abused trigger in real incidents
- **Don't echo secrets** — they're masked but `tee`-into-file then `cat`-the-file bypasses masking
- **Restrict who can approve workflow runs on PRs from forks** — repo setting
- **`GITHUB_TOKEN` permissions** — set to `contents: read` by default org-wide
- **Audit Marketplace actions** — they run with your repo's secrets

### Real Incidents to Read
- **tj-actions/changed-files (March 2025)** — popular action compromised, exfiltrated secrets from thousands of repos
- **Codecov bash uploader (2021)** — modified script in CI exfiltrated env vars
- **GitHub's own postmortems** — search `aka.ms` / GitHub blog for "Actions security"

### Tools
- [actionlint](https://github.com/rhysd/actionlint) — workflow linter
- [zizmor](https://github.com/woodruffw/zizmor) — security audit for workflows
- [act](https://github.com/nektos/act) — run workflows locally
- [Harden-Runner](https://github.com/step-security/harden-runner) — runtime egress filtering on the runner

### Self-Hosted Runners — Read This Before Enabling
- Default: a self-hosted runner on a public repo can be compromised by any contributor's PR. **Never** enable self-hosted runners on public repos without ephemeral runners.
- [Actions Runner Controller (ARC)](https://github.com/actions/actions-runner-controller) — ephemeral K8s pod runners
- [Philips Labs Terraform module for AWS EC2 ephemeral runners](https://github.com/philips-labs/terraform-aws-github-runner)

---

## GitLab CI

### Official Documentation
- [GitLab CI/CD docs](https://docs.gitlab.com/ee/ci/)
- [`.gitlab-ci.yml` keyword reference](https://docs.gitlab.com/ee/ci/yaml/)
- [Pipeline architecture](https://docs.gitlab.com/ee/ci/pipelines/pipeline_architecture.html)
- [CI/CD components catalog](https://docs.gitlab.com/ee/ci/components/) — reusable components (GitLab's answer to Actions/Marketplace)

### Core Concepts
- **Stages and jobs** — jobs in the same stage run in parallel; stages run sequentially
- **Runners** — shared (gitlab.com hosted), group, project; Docker/Kubernetes/Shell executors
- **Pipeline types** — branch, merge request, parent-child, multi-project, trigger
- **`rules:` vs `only/except:`** — `rules` is the modern way
- **`include:`** — pull in remote/local pipeline templates
- **CI/CD variables, masked vs. protected** — protected = only available on protected branches/tags
- **Environments and deployments** — first-class concept, integrates with manual approvals

### Security
- [GitLab CI security best practices](https://docs.gitlab.com/ee/ci/secrets/)
- [OIDC to AWS / GCP / Vault](https://docs.gitlab.com/ee/ci/secrets/id_token_authentication.html) — short-lived federated credentials
- [Protected branches](https://docs.gitlab.com/ee/user/project/protected_branches.html) + protected variables
- [Job tokens (`CI_JOB_TOKEN`)](https://docs.gitlab.com/ee/ci/jobs/ci_job_token.html) — scope which projects can use the token
- **Don't use `shell` executor on shared runners** — privilege boundary is nil
- **`when: manual` for prod deploys** with required role
- **SAST / DAST / Dependency Scanning / Secret Detection** — built-in templates (Premium tier for full set, basic SAST is free)
- **Container Scanning + License Compliance** built-in

### Tools
- [GitLab Runner](https://docs.gitlab.com/runner/) with Kubernetes executor for ephemeral pods
- Built-in [Secret Detection](https://docs.gitlab.com/ee/user/application_security/secret_detection/) (uses Gitleaks)
- [glab CLI](https://gitlab.com/gitlab-org/cli) — local pipeline manipulation

---

## Putting It Together — Reference Patterns

A typical secure flow:

1. Developer opens MR/PR → triggers pipeline.
2. Pipeline runs: `terraform fmt`, `terraform validate`, `tflint`, Checkov/tfsec, `terraform plan` against per-env workspace.
3. Plan output posted to MR/PR for human review.
4. On merge to `main`: pipeline assumes an IAM Role / GCP Service Account via **OIDC** (no static keys), runs `terraform apply` against staging.
5. Manual approval gate → apply against prod.
6. Drift detection runs on schedule, opens an issue if `plan` is non-empty.

References:
- [Terraform + GitHub Actions OIDC to AWS](https://aws.amazon.com/blogs/security/use-iam-roles-to-connect-github-actions-to-actions-in-aws/)
- [Terraform + GitLab CI OIDC to GCP](https://docs.gitlab.com/ee/ci/cloud_services/google_cloud/)
- [Atlantis](https://www.runatlantis.io/) — Terraform pull-request automation, MR-comment-driven workflow
- [Spacelift](https://spacelift.io/) / [env0](https://www.env0.com/) / [Scalr](https://scalr.com/) — managed Terraform orchestration (commercial)
- [Terraform Cloud / HCP Terraform](https://www.hashicorp.com/products/terraform) — HashiCorp's hosted offering

## How This Connects to the Other Files

- **Runners are Linux servers with production trust.** Jenkins controllers, self-hosted GitHub Actions runners, and GitLab Runner hosts hold deploy credentials and tokens with broad blast radius. Harden them per [linux-hardening.md](linux-hardening.md) *before* anything else here matters — a compromised runner is a compromised cloud account regardless of how well-written your Terraform is. Image-bake the runner OS (Packer + Ansible + DevSec roles) so new runners start hardened.
- The pipelines from this file are what apply the controls described in [aws-security.md](aws-security.md) and [gcp-security.md](gcp-security.md). The cloud-side hardening only sticks if the pipeline that touches the cloud is itself trusted.
- OIDC federation from GitHub Actions/GitLab CI to AWS/GCP is the same RFC 8693 token exchange referenced in [security-rfcs.md](security-rfcs.md).
- Container image building and signing in CI is where the supply-chain tooling from [container-security.md](container-security.md) (Sigstore, SLSA, SBOM via Syft, vuln scanning via Trivy) actually runs.
