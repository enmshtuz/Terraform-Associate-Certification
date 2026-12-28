Terraform use cases 

1. Multi-Cloud Deployment
2. Application Infrastructure Deployment, Scaling, and Monitoring Tools OR N-layered infra deployment
3. Self-Service Clusters
4. Policy Compliance and Management ( Sentinel policy-as-code )
5. PaaS Application Setup ( Heroku )
6. Software Defined Networking
7. Kubernetes
8. Parallel Environments
9. Software Demos


Provider vs Core

Graphs, plans, state -> Core

Provider authenticates to the platform. Maps Terraform's lifecycle into platform's API, deciding what forces change vs replacement
Provider does NOT hold state, plan changes, order operations


Three registry tiers

1. Official
2. Partner - An third-party from Hashicorp's TPP ( Technology Partner Program ) - verified publisher
3. Community - unverified publisher

