# Welcome to the Terraform-Github-Best-practices

# Terraform Best Practices and coding standards

## Modularize Your Code (Adopt DRY principle wherever possible in your IaC)

* Modular Design involves breaking your Terraform configuration into reusable modules. This practice not only makes it easier to manage infrastructure at scale but also fosters efficiency, reusability, and testability.

When organizing child modules within a single repository, these modules can be thoroughly tested using tools like Terratest for integration testing and Checkov for static code analysis to ensure security and policy compliance. Once these child modules are well-tested, they can be automatically invoked in different environments via the root modules.

This approach brings several key benefits:

	1.	Reusability: By maintaining a library of well-tested, reusable child modules in a single repository, you avoid duplicating code across projects and environments.
	2.	Quality Assurance: Because the child modules are pre-tested with tools like Terratest (for infrastructure validation) and Checkov (for compliance/security checks), you can confidently integrate them into any Terraform project.
	3.	Efficiency in CI Pipelines: When child modules are thoroughly tested, root modules in your CI/CD pipelines will require fewer tests and validations. This significantly reduces CI testing time since the modules being used are pre-certified for correctness and policy adherence.
	4.	Standardization: Using centrally managed and well-tested modules enforces standard practices across teams, ensuring consistency in infrastructure deployment.

By modularizing your Terraform code in this manner, you not only optimize infrastructure management but also accelerate CI workflows, resulting in faster, more reliable deployments across environments. Use official Terraform registry modules wherever possible, azure rm provider supports almost all major resources through its official Terraform registry. If customization is required then go for creating custom modules which suits your system needs.

## Applying the SOLID principles to Terraform coding styles can greatly improve the maintainability, scalability, and readability of your Infrastructure as Code (IaC).
### Single Responsibility Principle (SRP)
Advantages of SRP:

	1.	Maintainability: If a change is required (e.g., updating security group rules), you can modify only the security_group module without affecting other parts like the VPC or EC2 instance management.
                module "vpc" {
                              source   = "./modules/vpc"
                              vpc_cidr = "10.0.0.0/16"
                             }
                module "security_group" {
                             source       = "./modules/security_group"
                             vpc_id       = module.vpc.vpc_id
                             ingress_cidr = "0.0.0.0/0"
                             }
	2.	Reusability: Each module can be reused independently in other projects. For example, the vpc module could be used for another project that does not require EC2 instances.
	3.	Testability: You can test each module individually, ensuring each component works correctly before combining them.

By breaking down your modules based on their single responsibility, you keep your infrastructure code clean, easy to maintain, and scalable.

### Open/Closed Principle (OCP) Example in Terraform
Modules should be open for extension but closed for modification. This means that you should be able to add new functionality without changing the existing module code. Instead, use inputs (variables) or outputs to extend module behavior while keeping the core logic intact.

        1.Reusability: The same module can be reused across different environments or configurations without modifying its code.
                
                Dev environment
                module "storage_dev" {
                              source                = "./modules/storage_account"
                              storage_account_name  = "devstorageacct"
                              resource_group_name   = "dev-rg"
                              location              = "West Europe"
                              account_tier          = "Standard"
                              replication_type      = "LRS"
                                     }

                Prod environment
                module "storage_prod" {
                              source                = "./modules/storage_account"
                              storage_account_name  = "prodstorageacct"
                              resource_group_name   = "prod-rg"
                              location              = "East US"
                              account_tier          = "Premium"
                              replication_type      = "LRS"
                                       }

	2.Maintainability: You only need to maintain one version of the module while customizing it for different use cases

### Liskov Substitution Principle (LSP)

Terraform modules should be flexible enough that they can be substituted with different implementations without having to rewrite the rest of the Terraform code. For example, you might want to swap an EC2 instance module with an autoscaling group module, or even replace a compute service (e.g., EC2) with a serverless solution like AWS Lambda, without making major changes to the rest of the infrastructure.
        
        1.Flexibility: The infrastructure can be adapted to different use cases (e.g., scaling compute instances) without rewriting 
          existing configurations.
                Using the EC2 instance module
                module "compute" {
                                  source        = "./modules/ec2_instance"
                                  instance_type = "t2.micro"
                                 }
                Later, you can switch to the autoscaling group module
                module "compute" {
                                 source        = "./modules/autoscaling_group"
                                 instance_type = "t2.micro"
                                 }
	2.Reusability: Modules are designed in a way that they can be reused across different projects or environments with minimal changes.
	3.Future-Proof: As infrastructure evolves, swapping one module for another becomes easy, reducing the risk of breaking the configuration.

### Interface Segregation Principle
Terraform modules become more focused, flexible, and easier to maintain, allowing consumers to use only the inputs and outputs they need for their specific use cases.

### Dependency Inversion Principle in Terraform
	1.	Abstraction through outputs: The VNet module exposes its ID as an output, abstracting the details of how the VNet is created. This output can then be passed to the VM module, which does not need to know the specifics of the VNet.
                  Calling the VNet module
                  module "vnet" {
                                 source = "./modules/vnet"
                                }

                  Passing VNet ID output from the VNet module to the VM module
                  module "vm" {
                              source  = "./modules/vm"
                              vnet_id = module.vnet.vnet_id
                              }
	2.	Loose coupling: The VM module only depends on the abstracted output (vnet_id), not the details of the VNet’s configuration. This makes it easier to swap the VNet module with another implementation without modifying the VM module.

# Terraform Codebase Standards

In my previous roles I took initiatives to improve the codebase standards of my IaC repos consistently over a period of time. Some of the things I learned from those experiences are as follows:-

## Module versioning
   Why Terraform Modules Should Use Semantic Versioning (SemVer)

Semantic versioning (SemVer) is the recommended way to version Terraform modules, especially when modules are being referenced from a root module in a different repository. This approach allows for predictability, control, and compatibility when managing infrastructure at scale. Here’s why using semantic versioning is important:

Benefits of Using Semantic Versioning

	1.	Predictability and Stability:
		SemVer follows the format MAJOR.MINOR.PATCH, where:
		MAJOR: Introduces breaking changes.
		MINOR: Adds functionality in a backward-compatible manner.
		PATCH: Introduces backward-compatible bug fixes.
		This gives you confidence in what changes to expect. For example, updating from 1.0.0 to 1.1.0 means new features, but 1.0.0 to 2.0.0 indicates breaking changes that may require updates to dependent code.
	2.	Compatibility Control:
		Using SemVer allows you to specify which module versions are compatible with your infrastructure. You can specify version constraints like ~> 1.0 to allow automatic updates for minor and patch versions but prevent breaking changes (i.e., updates to 2.x.x).
		Example in Terraform:
                                  module "network" {
                                             source  = "git::https://github.com/company/network-module.git?ref=v1.0.0"
                                             vpc_cidr = "10.0.0.0/16"
                                                   }


		This ensures your infrastructure remains stable and that only known, tested changes are applied.

	3.	Improved Collaboration:
		Teams working on different parts of the infrastructure (or across different repositories) can clearly communicate the impact of module updates through versioning. When using SemVer, changes are predictable, and each version communicates whether there are breaking changes or not.
	4.	Backward Compatibility:
		With SemVer, it’s easy to maintain backward compatibility across environments (e.g., dev, staging, prod). By pinning specific versions in your root modules, you can ensure consistent behavior across environments without worrying about accidental breaking changes from module updates.

Why Not to Use Git SHAs for Module References

	1.	Lack of Clarity:
		A Git SHA is a cryptographic hash that identifies a specific commit in a repository. While it guarantees that the exact code version is used, it offers no information about the nature of changes. For example, using SHA abcdef12345 doesn’t communicate whether that commit contains breaking changes, bug fixes, or minor feature updates.This lack of transparency makes it difficult to understand what version you’re using or how it impacts your infrastructure.
	2.	Impedes Collaboration:
		When using Git SHAs, it’s hard to know what changes were introduced in each commit without manually checking the commit history. This slows down collaboration and makes it harder for teams to track versions or roll back in case of issues.
		Example (less readable and harder to manage):

                 module "network" {
                                  source  = "git::https://github.com/company/network-module.git?ref=abcdef12345"
                                  vpc_cidr = "10.0.0.0/16"
                                  }


	3.	No Structured Release Process:
		Using Git SHAs bypasses a formal release process. With SemVer, you can maintain a structured release process (e.g., v1.0.0, v1.1.0, etc.), which ensures proper testing and validation for each new version. Relying on SHAs skips this process and might cause issues if the referenced commit wasn’t properly tested.
		This can result in unpredictability if an arbitrary commit is used without the awareness of what changes or issues that commit might introduce.
	4.	Difficult Rollback:
		While it’s possible to pin a specific SHA for module versions, rolling back becomes tricky. You’d have to manually track the SHAs of previous working commits, whereas with SemVer, you can easily roll back to a known version (v1.0.0).

Best Practices for Using Semantic Versioning in Terraform

	1.	Pin Exact Module Versions:
		Pinning the exact version (e.g., ref=v1.0.0) ensures that the root module always uses the same version of the module, 
                guaranteeing consistency across environments.
	2.	Version Constraints:
		Use version constraints to allow safe automatic updates without introducing breaking changes. Example:

                 module "network" {
                                  source  = "git::https://github.com/company/network-module.git?ref=~>1.0.0"
                                  }


		This ensures you get patch updates but avoid breaking changes from a new major version.

	3.	Use Releases or Tags in GitHub:
		When working with modules stored in Git repositories, use tags to mark module versions (e.g., v1.0.0, v1.1.0). These tags are referenced when importing modules, making it easy to track versions.
	4.	Change Logs:
		Maintain a changelog for each version, describing what has been added, changed, or fixed. This gives users context when upgrading or rolling back to specific versions.

Conclusion

Using semantic versioning in Terraform module references enables predictability, stability, and better collaboration across teams. By avoiding the use of Git SHAs, you ensure that the modules are not only stable but also readable and maintainable over time. It also allows infrastructure teams to easily understand the impact of changes and manage upgrades or rollbacks with confidence.


## Best CI practices 

Summary of Best Practices for Enterprise Terraform CI:

### Environment isolation using workspaces and remote state.
        When to Use Workspaces
        Workspaces are ideal when:
	•	You have similar infrastructure across different environments (e.g., dev, staging, and prod).
	•	You want to avoid duplicating code across environments.
	•	You need state file isolation without creating multiple repositories.

       Use workspace cautiously as sometimes we might use wrong workspace with terraform apply and plan commands. I have automated this step 
       Using simple scripts which prompt for workspace selection every time we run Terraform cli commands. 
       
       When Not to Use Workspaces
       Consider alternatives (like separate directories or repositories) when:
	•	Your environments have vastly different configurations.
	•	You require more resource-level isolation (beyond just state file separation).
	•	You’re managing infrastructure with fundamentally different services or architectures across environments.

### Automated checks (fmt, validate, tflint) to catch errors early.

Running these checks sequentially can lead to longer pipeline times. Instead, run them in parallel to reduce the overall runtime.
In most CI tools, you can execute jobs in parallel by using independent steps for each command.

Run terraform fmt, validate, and tflint locally before committing changes to reduce the load on CI pipelines. Using pre-commit hooks automates these checks locally and ensures they are caught early, minimizing issues pushed to CI.

If your repository contains multiple Terraform directories (for example, separate directories for networking, compute, and storage), you can split the workflows for each directory and run them independently.

Ensure branch protection policies are in place along with above CI checks

### Version pinning for providers and modules.

Version pinning is critical for ensuring consistency, stability, and predictability in your Terraform configurations. By following these best practices for both providers and modules.

Use semantic versioning (~> operator) to allow for minor and patch updates while preventing breaking changes.
Avoid Git SHAs for modules, and instead use tags or version numbers to maintain clarity and control.

Regularly review and update versions during controlled upgrade windows to benefit from improvements and bug fixes without breaking your infrastructure.

### Security scanning to detect misconfigurations and vulnerabilities.

Several open-source and commercial tools are available that specialize in scanning Terraform code for security misconfigurations and compliance violations. Here’s a breakdown of the most popular tools.

* Checkov:- Checkov is an open-source static analysis tool developed by Bridgecrew that scans Terraform code for misconfigurations related to security and compliance. It uses predefined policies that can be customized based on your organization’s needs.

* KICS:- KICS is an open-source tool that scans IaC (Infrastructure as Code) files, including Terraform, to detect security issues and misconfigurations. It’s developed by Checkmarx and provides a large set of security queries.

* A vaild point to remember while using these tools is sometimes they might flag false positives and cause pipeline failures and delays. For example you might wanna enable ingress on a specific port for a valid purpose and this might be flagged in pipeline execution.

### Parallel execution and caching to improve pipeline performance.

* Cache selectively: Only cache data that is reusable across multiple runs, such as downloaded providers or modules. Avoid caching large, dynamically generated data (like Terraform state files).

* Cache expiration: Set an expiration policy for caches to avoid long-term storage of stale or outdated dependencies.

* Parallelize tasks to minimize idle time and maximize resource utilization. Even during local execution try to use terraform apply -parallelism=15, For most scenarios, the default parallelism of 10 is sufficient. However consider using this sparingly because you might run into Rate-limited APIs: If you’re working with cloud providers or APIs that impose rate limits, reducing the number of concurrent requests can prevent failures due to excessive requests.

### Automated testing with tools like Terratest.

* Consider using Unit testing your child modules in that specific repositories. This will help promote usage of well tested modules in your main terraform configuration. This will also reduce the need for re-run unit test stages of pipeline again in your main configuration pipelines.

* Use mocks where possible instead of creating entirely new application. Make sure you delete orphaned infrastructure after testing has been completed.
 
### Manual approval gates for applying changes.

* Always have manual approval gates whenever deploying into staging or production this will help to promote controlled change management and release management for continuous deployments.

* Make sure you log these changes to slack or email for posterity during incident these information will be quite helpful.

### Secrets management to securely handle sensitive data in CI pipelines.

* Secrets can be securely stored in dedicated services such as AWS Secrets Manager, Azure Key Vault, Google Secret Manager, or HashiCorp Vault.

* Use data block to retrieve them securely into Terraform configuration. Alternatively they can be injected as secrets into CI/CD pipelines (github secrets, jenkins secrets plugin) or local env during local runs. Use this block sparingly as it creates external dependencies which might add to more pipeline time.  

* Make sure you always use sensitive with variables
             `variable "db_password" { type = string sensitive = true }`

## Terraform effective Troubleshooting 

* Set TF_LOG=DEBUG or TF_LOG=TRACE for the most detailed logs. Remember to unset it or set it to TF_LOG=ERROR for production runs to avoid verbose output.

* Review the plan before running terraform apply, especially in production environments. Use /tmp/dir to store all the local terraform plans, better way to do it is using git hooks in local repo. This will make sure for each run the terraform will log the output to a specific directory and make sure you delete them frequently to reduce disk utilization.

* Terraform builds a dependency graph (Directed acyclic graph) based on resource definitions. If resources are being created in the wrong order, you may need to explicitly define dependencies using the depends_on attribute. Use open source tools like blast radius, Graphviz, or Infracost is a popular tool for cost estimation with Terraform, but they also provide a way to generate visual dependency graphs. This helpful in documentation of our infrastructure as well.

<img width="630" alt="Screenshot 2024-10-14 at 19 30 15" src="https://github.com/user-attachments/assets/321cf3fc-193c-45c8-a2a7-979286b5604f">

* For dealing with Terraform destroy pipeline failures use `terraform apply -refresh=true` instead of `terraform state rm` for managing stale 
  resources in the state file.

* Employ drift detection mechanism to identify drifts early on before leading to incidents. We can use this as a cron pipeline running 
  overnight everyday and pushing the failure logs to communication channels like (slack, emails). If you are a Terraform cloud or enterprise 
  user you would get this feature out of the box.

## Terraform Workflow Improvements

* Better state file management using remote backend configuration like storage account with state locking provided by Terraform in acquiring lease effectively in distributed settings. Also consider leveraging Azure locks resources for locking it avoid accidental deletion during terraform runs especially for production terraform workspace. They should work well with storage account configuration such as versioning and soft delete.

* Consider using pull request automation for terraform codebases using tools like atlantis, spacelift etc. Alantis is an open source terraform workflow automation tool to generate automated plans for IaC code base. Although for production terraform apply i would not suggest using atlantis workflow.

* Maintain good PR standards using Pre-Commit Hooks and code quality tools in your repository. Ensure Small, Focused PRs with detailed summary and supporting documents.

* Consider using tools like [terraformer](https://github.com/GoogleCloudPlatform/terraformer) to generate Terraform code for existing infrastructure. It might helpful for migrating large configuration into terraform with little effort and its a bit faster. We could consider modify the terraform code once we have a boilerplate of our existing infrastructure.

* Try to utilize terraform idempotency wherever possible, use this to deploy applications as well ex Terraform has helm provider we can easily use this to deploy applications into K8s using terraform. This enable's us to deploy entire system i.e application plus corresponding infrastructure using terraform make unified deployements and treating the platform as system which promotes immutability. 



