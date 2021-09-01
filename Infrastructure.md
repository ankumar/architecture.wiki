# APIs
  * API 360 - **“your data model is not your object model is not your resource model is not your message model”**
    * [API design 101](https://cloud.google.com/blog/products/api-management/api-design-101-links-our-most-popular-posts)
    * [Level 3 REST](https://level3.rest/)
    * [API Design Systems](https://apidesign.systems/)
  * Postman Public workspaces, Ex: https://www.postman.com/salesforce-developers 
    * Products API Blueprint - https://www.postman.com/api-evangelist/workspace/products-api-blueprint/overview 
    * AWS Workspace - https://www.postman.com/api-evangelist/workspace/amazon-web-services-aws/overview 
    * SOAP APIs - https://www.postman.com/cs-demo/workspace/public-soap-apis/overview 
    * REST APIs - https://www.postman.com/cs-demo/workspace/public-rest-apis/overview 
    * GraphQL APIs - https://www.postman.com/cs-demo/workspace/public-graphql-apis/overview 
  * Auth
    * RBAC - https://puppet.com/docs/pe/2021.2/rbac-api.html
 

# Auth

## Identity Platforms
  * [AWS Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-identity-federation.html)
  * [Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/)
  * [Google Cloud](https://cloud.google.com/identity-platform)
  * [Okta / Auth0](https://auth0.com/intro-to-iam/)
 
# Containers

* Easy Way?
  * GCP Cloud Run - https://cloud.google.com/run/
    * FAQ - https://github.com/ahmetb/cloud-run-faq 
    * Anthos - https://cloud.google.com/anthos/docs/setup/public-cloud
  * Introducing AWS App Runner - https://aws.amazon.com/blogs/containers/introducing-aws-app-runner/
  
# Data

* Processing
* Warehouse
* Vizualization
* Orchestration
  * Scheduler
  * Workflows
  * Pub/Sub

# Testing
  * [talk about testing](https://dannorth.net/2021/07/26/we-need-to-talk-about-testing/)

# As a service

## Identity Providers (IdPs)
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

## Database
  * MySQL / PostgreSQL
  * Cassandra / Redis

## Queues
  * Kafka

## Monitoring
  * DATADOG

## Security
  
# Open Source
 * https://github.com/ory 
 * https://www.keycloak.org/ 
 * https://www.authorizon.com/
* -
  * https://github.com/porter-dev/dex
  * https://github.com/uc-cdis/fence   
  * https://www.haproxy.com/blog/haproxy-enterprise-offers-saml-based-single-sign-on/
  * https://github.com/yahoo/k8s-athenz-istio-auth / https://www.athenz.io/comparison.html#general
  * https://www.athenz.io/
  * "extracted our common patterns around OIDC and JWT into a shared Go library that is now used between HashiCorp products. Really nice way to integrate auth and includes wonderful testing helpers. Much easier than direct low-level lib integration." - https://github.com/hashicorp/cap
  * Kubernetes
    * https://kubernetes.io/docs/reference/access-authn-authz/authentication/  
    * https://backstage.io/docs/auth/ 
    * https://clutch.sh/docs/advanced/auth 
  * OpenTelemetry
    * [Well Instrumented](https://redmonk.com/jgovernor/2021/06/08/aws-well-instrumented-on-instrumentation-observability-and-ecosystems/)


# Concepts

- **Cloud Computing**
  - [The NIST Definition of Cloud Computing](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf)
> **Software as a Service (SaaS)** - The capability provided to the consumer is to use the provider’s applications running on a cloud infrastructure. The applications are accessible from various client devices through either a thin client interface, such as a web browser (e.g., web-based email), or a program interface. The consumer does not manage or control the underlying cloud infrastructure including network, servers, operating systems, storage, or even individual application capabilities, with the possible exception of limited userspecific application configuration settings 
  - **SaaS** - [What is SaaS?](https://www.oracle.com/applications/what-is-saas/)
    - SaaS Community - https://github.com/saas-community/saas-links
    
- **Identity** - [When the internet was built it, wasn’t built with essential piece of plumbing, that’s identity](https://openid.net/2016/09/27/the-foundation-of-internet-identity/)
  - [Okta Identity 101](https://www.okta.com/identity-101/)
    - Single Sign-on (SSO) Experience - https://auth0.com/intro-to-iam/what-is-single-sign-on-sso/
  - [Open Standards](https://www.forgerock.com/platform/common-services/open-standards)
  - [Implementing OpenID Connect and OAuth 2.0 – Tips from the Trenches - Dominick Baier](https://www.youtube.com/watch?v=QpkVnB-N20c)
    - OpenID Connect - https://openid.net/connect/ (https://en.wikipedia.org/wiki/List_of_OAuth_providers)
      - Finance - https://fapi.openid.net/
    - [OAuth 2 Simplified](https://aaronparecki.com/oauth-2-simplified/)
    - [OAuth 2.0 Flows (Simplified)](https://dev.to/hem/oauth-2-0-flows-explained-in-gifs-2o7a)
    - [OpenID Connect](https://developer.yahoo.com/oauth2/guide/openid_connect/#key-concepts)
    - [OpenID Connect - id_token, what they are, how they work](https://www.youtube.com/watch?v=3u1el6f6mdE)
    - [Difference Between OAuth, OpenID Connect, and SAML](https://www.okta.com/identity-101/whats-the-difference-between-oauth-openid-connect-and-saml/)

- **AuthZ**, Access control models like ACL, RBAC, ABAC - https://www.okta.com/identity-101/authentication-vs-authorization/
  - [All About AuthZ](https://speakerdeck.com/dschenkelman/all-about-authz) | [Video](https://www.youtube.com/channel/UCZuLNqvV4oUMVyNq70mFF0g)
  - [Azure AD Authentication vs. Authorization](https://docs.microsoft.com/en-us/azure/active-directory/develop/authentication-vs-authorization)
  - https://learn.sandcastle.cloud/intro/authz-and-sandcastle#what-is-authorization-authz
  - [Authorization FAQ](https://docs.authzed.com/concepts/authz) 
  - [Zanzibar-based implementations](https://authzed.com/blog/zanzibar-implementations/)
  
- **Infrastructure Facets**
  - Data - [Warehouse, Lake & Lakehouse](https://databricks.com/blog/2021/08/30/frequently-asked-questions-about-the-data-lakehouse.html)
  - Serverless - [“managed services that scale to zero”](https://redmonk.com/rstephens/2018/12/14/serverless-more-than-just-functions/) 
    - Serverless - [Well-Architected Serverless](https://www.youtube.com/watch?v=NFtZSvywRew&t=3071s)
  - As Software - https://www.pulumi.com/docs/intro/concepts/
  - As Platform - **Kubernetes Resource Model**
    - https://twitter.com/kelseyhightower/status/935252923721793536?lang=en
    - https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources
    - https://github.com/kcp-dev/kcp
      - https://github.com/askmeegs/learn-krm
  - As "Edge" - 


