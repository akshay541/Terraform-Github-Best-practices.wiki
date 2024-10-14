# Welcome to the Terraform-Github-Best-practices wiki!

## Terraform best coding standards

Modularize Your Code (Adopt DRY principle wherever possible in your IaC)

* Modular Design involves breaking your Terraform configuration into reusable modules. This practice not only makes it easier to manage infrastructure at scale but also fosters efficiency, reusability, and testability.

When organizing child modules within a single repository, these modules can be thoroughly tested using tools like Terratest for integration testing and Checkov for static code analysis to ensure security and policy compliance. Once these child modules are well-tested, they can be automatically invoked in different environments via the root modules.

This approach brings several key benefits:

	1.	Reusability: By maintaining a library of well-tested, reusable child modules in a single repository, you avoid duplicating code across projects and environments.
	2.	Quality Assurance: Because the child modules are pre-tested with tools like Terratest (for infrastructure validation) and Checkov (for compliance/security checks), you can confidently integrate them into any Terraform project.
	3.	Efficiency in CI Pipelines: When child modules are thoroughly tested, root modules in your CI/CD pipelines will require fewer tests and validations. This significantly reduces CI testing time since the modules being used are pre-certified for correctness and policy adherence.
	4.	Standardization: Using centrally managed and well-tested modules enforces standard practices across teams, ensuring consistency in infrastructure deployment.

By modularizing your Terraform code in this manner, you not only optimize infrastructure management but also accelerate CI workflows, resulting in faster, more reliable deployments across environments.

[Implement dry in terraform code base](https://github.com/akshay541/Terraform-Github-Best-practices/tree/main/Terraform-best-practices/usage-of-dry)