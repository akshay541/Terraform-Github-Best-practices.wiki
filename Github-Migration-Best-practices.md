# Github Migration consideration

## Mono Repo vs Multi Repo

* The decision between choosing mono repo or multi repo would depend upon multiple factors. Consider the following before making a decision 
  1. Team Structure and Responsibilities
  2. Versioning and Dependency Management
  3. CI/CD Pipeline Complexity
  4. Collaboration and Cross-Team Workflows
  5. Security and Access Control
  6. Codebase Size and Complexity
  7. Refactoring and Large-Scale Changes
  8. Onboarding New Developers
  9. Build and Test Performance
  10. Deployment Flexibility
   
             * Monorepo offers simplicity, consistency, and tight integration, but can become unwieldy as the project scales and introduces 
             slower pipelines, merge conflicts, and reduced access control granularity.
	     
             * Multi-repo offers flexibility, security, and modularity, but comes with the trade-off of increased coordination, more complex 
             dependency management, and harder-to-track cross-repo changes.

## Repo template standards  
  * Using a standardized template for new repositories and keeping it same across all of the organisation.
  * Consider using Terraform or any IaC/Config as code to maintain repositories across organisation, It simplifies the management of RBAC, 
    Branch policies, repository standards across the organisation.
  * Terraform has github provider, this is also useful in context of using to create github secrets and pulling the secrets from remote vaults 
    and injecting them as github secrets into the CI/CD pipelines.
  * Make sure to maintain authentication/authorization policies in place for all the repos in the organisation.

## RBAC and Branch protection
 * Enable Branch Protection on Critical Branches: Always protect branches such as main, production, and develop to ensure they are stable 
     and reliable.
 * Require PR Reviews for Changes: Enforce peer reviews to maintain code quality and catch bugs or security issues early.
 * Require CI/CD Checks: Mandate that CI checks (like tests or security scans) pass before merging changes. This automates quality control and 
   reduces the risk of introducing errors into critical branches.
 * Limit Push Access: Restrict direct pushes to critical branches to avoid accidental or unauthorized changes.
 * Regularly Review Protection Rules: As the project grows, adjust branch protection rules to match new workflows, security requirements, and 
   team structures.
 * Consider configuring above using terraform.
   
## DR and Backup
  * Although git is distributed in nature and every engineer would have atleast one single copy of entire repo history locally, But is does 
    n't technically include all the metadata and configuration so we might wanna automate that process by uploading entire repository to 
    remote object storage like storage account.
  * Create a dedicated backup process to meet your RTO/RPO requirements of the team