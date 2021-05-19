## Auth

* Identity - https://www.okta.com/identity-101/
  * Single Sign-on (SSO) Experience - https://auth0.com/intro-to-iam/what-is-single-sign-on-sso/
* Identity Providers (IdPs)
  * [Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/external-identities/)
  * [Google Workspace (Formerly G Suite)](https://cloud.google.com/architecture/identity)
  * PingIdentity
  * OneLogin
  * OpenID
  * GitHub
  * [GitLab](https://docs.gitlab.com/ee/administration/auth/README.html)
  * SAML 2.0 Identity Providers ( System for Cross-domain Identity Management (SCIM) 2.0 - Manage users and groups centrally in your IdP and setup synchronization between Acuity and your SAML 2.0 identity providers )
    * Azure AD
    * Okta
    * Google Workspace (Formerly G Suite)

* Standards
  * [Difference Between OAuth, OpenID Connect, and SAML](https://www.okta.com/identity-101/whats-the-difference-between-oauth-openid-connect-and-saml/)
  * [OAuth 2.0 Flows (Simplified)](https://dev.to/hem/oauth-2-0-flows-explained-in-gifs-2o7a)

* Identity Platforms
  * [AWS Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-identity-federation.html)
  * [Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/)
  * [Google Cloud](https://cloud.google.com/identity-platform)
  * [Okta / Auth0](https://auth0.com/intro-to-iam/)
  * [AuthZ Services](https://docs.authzed.com/) 

* Open Source
  * https://github.com/uc-cdis/fence   
  * https://www.authorizon.com/ 
  * https://www.haproxy.com/blog/haproxy-enterprise-offers-saml-based-single-sign-on/
  * https://github.com/yahoo/k8s-athenz-istio-auth / https://www.athenz.io/comparison.html#general
  * https://www.keycloak.org/ 
  * Kubernetes
    * https://kubernetes.io/docs/reference/access-authn-authz/authentication/  
    * https://backstage.io/docs/auth/ 
    * https://clutch.sh/docs/advanced/auth 

## Data

* Processing
* Warehouse
* Vizualization
* Orchestration
  * Scheduler
  * Workflows
  * Pub/Sub

## Container

* Container Platforms
  * Cloud Run - https://cloud.google.com/run/
    * FAQ - https://github.com/ahmetb/cloud-run-faq 
    * Anthos - https://cloud.google.com/anthos/docs/setup/public-cloud
  * Introducing AWS App Runner - https://aws.amazon.com/blogs/containers/introducing-aws-app-runner/

## APIs
  * API 360 - **“your data model is not your object model is not your resource model is not your message model”**
    * [API design 101](https://cloud.google.com/blog/products/api-management/api-design-101-links-our-most-popular-posts)
  * Postman Public workspaces, Ex: https://www.postman.com/salesforce-developers 
    * Products API Blueprint - https://www.postman.com/api-evangelist/workspace/products-api-blueprint/overview 
    * AWS Workspace - https://www.postman.com/api-evangelist/workspace/amazon-web-services-aws/overview 
    * SOAP APIs - https://www.postman.com/cs-demo/workspace/public-soap-apis/overview 
    * REST APIs - https://www.postman.com/cs-demo/workspace/public-rest-apis/overview 
    * GraphQL APIs - https://www.postman.com/cs-demo/workspace/public-graphql-apis/overview 

## Applications

* Protocol Buffers - https://buf.build/
* Docs & Changes - https://useoptic.com/
* Viz - https://www.akitasoftware.com/

* Microservices - https://temporal.io/

* Automation
  * https://www.moment.dev/, Any relation to Open Source [Clutch?](https://clutch.sh/docs/about/what-is-clutch?)

## Views

* [Explore assets and their relationships across your technical infrastructure.](https://github.com/lyft/cartography)
  
---

### Signal:

- https://backstage.io/ 
- https://kubevela.io/#/ 

### Noise:

iOS & Android for IaC Frameworks - https://devops.com/iac-frameworks-vendor-specific-or-multi-cloud/ 
- https://aws.amazon.com/proton/  
- https://github.com/Azure/bicep 

Microsoft Bedrock
1. https://github.com/microsoft/bedrock
2. https://github.com/microsoft/spektate
3. https://github.com/microsoft/bedrock-cli
- https://github.com/magicaks

- https://clutch.sh/ 

- https://hub.tekton.dev/ 
- https://gitlab.comwork.io/oss/tekton-task-images 
 
**Security Policy** 

**Database** 

1. https://schemahero.io/ 

**Cloud IAM / AuthN / AuthZ / RBAC / ABAC** 

https://www.youtube.com/watch?v=K65e5QRQ1tc 

**1. Applications** 

API - I love this definition, **API is a promise**  from video series **What is an API** 

1. It’s a Promise! - https://www.youtube.com/watch?v=gFu7CQKmBeQ 
2. The Fundamentals - https://www.youtube.com/watch?v=_nAfNxhzJy0 
3. APIs & Products - https://www.youtube.com/watch?v=VNwAYyfQ8Bw 
4. It’s a Language! - https://www.youtube.com/watch?v=wDYeU2T4v2o 

**GraphQL:** 

- A Thread about coupling concerns around GraphQL implementations https://twitter.com/samnewman/status/1346749556583780352 

**Protobuf:** 

https://docs.buf.build/ 
 
**Database:** 

- https://www.liquibase.org/ 
- https://medium.com/google-cloud/liquibase-spanner-extension-6df18d3829f3 

**Cassandra:** 

- https://stargate.io/ 

**Containers:** 

[Buildpacks](https://buildpacks.io/)
- [Azure](https://docs.microsoft.com/en-us/cli/azure/acr/pack?view=azure-cli-latest)
- [GCP](https://github.com/GoogleCloudPlatform/buildpacks)
- [Comparing containerization methods: Buildpacks, Jib, and Dockerfile](https://cloud.google.com/blog/topics/developers-practitioners/comparing-containerization-methods-buildpacks-jib-and-dockerfile)

Security
- https://github.com/aquasecurity/trivy#table-of-contents 
- https://github.com/aquasecurity/starboard 

**2. Kubernetes** 

- https://www.platformer.com/products/platformer-console/overview
- https://github.com/kubernetes-sigs  
- https://github.com/Azure/azure-service-operator 
- https://techcommunity.microsoft.com/t5/azure-arc/azure-arc-enabled-kubernetes-is-now-generally-available/ba-p/2174859  
- https://github.com/aws-controllers-k8s/community  
- https://cloud.google.com/config-connector/docs/overview 
- https://twitter.com/embano1/status/1346437160031969282 
- https://cdk8s.io/ 
- https://about.gitlab.com/direction/package/helm_chart_registry/ 
- https://danielmangum.com/posts/crossplane-infrastructure-llvm/
- https://github.com/crossplane/crossplane/tree/master/design 
- https://www.jetstack.io/ 
- https://www.powertools.dev/ 
- https://tilt.dev/ 
- https://github.com/fluxcd/helm-operator-get-started 
- https://www.gitpod.io/docs/ 
- https://www.forbes.com/sites/janakirammsv/2021/02/20/microsoft-aims-to-simplify-cloud-native-development-with-the-dapr-project 
- https://github.com/deislabs/akri
- https://keptn.sh/ 
- https://www.shipa.io/
- https://draft.sh/

**3. DevOps / SRE** 

- https://statusfy.co/ 
- https://optimyze.cloud/about/  
> Full-system lightweight continuous profiling for Linux Kernel, C/C++, Rust, Golang, Python, JVM, PHP (with Ruby and Node planned for the future) 
- https://cuelang.org/ 
- https://github.com/GoogleCloudPlatform/fourkeys 
- https://gtoolkit.com/
 
**4. Low-Code & No-Code** 

- https://cloudmaker.ai/ 
- https://tufan.io/  
- https://steampipe.io/
