# Welcome to the Terraform-Github-Best-practices wiki!

# Terraform best coding standards

## Modularize Your Code (Adopt DRY principle wherever possible in your IaC)

* Modular Design involves breaking your Terraform configuration into reusable modules. This practice not only makes it easier to manage infrastructure at scale but also fosters efficiency, reusability, and testability.

When organizing child modules within a single repository, these modules can be thoroughly tested using tools like Terratest for integration testing and Checkov for static code analysis to ensure security and policy compliance. Once these child modules are well-tested, they can be automatically invoked in different environments via the root modules.

This approach brings several key benefits:

	1.	Reusability: By maintaining a library of well-tested, reusable child modules in a single repository, you avoid duplicating code across projects and environments.
	2.	Quality Assurance: Because the child modules are pre-tested with tools like Terratest (for infrastructure validation) and Checkov (for compliance/security checks), you can confidently integrate them into any Terraform project.
	3.	Efficiency in CI Pipelines: When child modules are thoroughly tested, root modules in your CI/CD pipelines will require fewer tests and validations. This significantly reduces CI testing time since the modules being used are pre-certified for correctness and policy adherence.
	4.	Standardization: Using centrally managed and well-tested modules enforces standard practices across teams, ensuring consistency in infrastructure deployment.

By modularizing your Terraform code in this manner, you not only optimize infrastructure management but also accelerate CI workflows, resulting in faster, more reliable deployments across environments.

[Implement dry in terraform code base](https://github.com/akshay541/Terraform-Github-Best-practices/tree/main/Terraform-best-practices/usage-of-dry)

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