# Perspectives

> Circa 2008 on Open Source vs Open Standards [1] & lack of portability between SaaS [2]
> Which one is more important open source or open standards? According to Opera Software's CEO Jon S. von Tetzchner it's open standards. A lot of people seem to agree:
> "open standards ARE more important than the licensing of an individual piece of software. Who cares what license the software someone uses is, as long as its always possible to replace it, and freely compete, which a free and open standard ensures."
> I disagree and I'm starting to feel like a lone voice here, maybe I'm wrong? Well let's go through my reasoning. I happen to agree with Bob Suter that "the easy availability of software can accelerate the adoption of a standard" and that adoption makes something a standard or not. For me, the fastest way of achieving such adoption is through providing an operational means of implementing an open standard - which means open source. So in my view, if you want portability you will need **BOTH open standards AND open source. BOTH are important**.
> 1. https://blog.gardeviance.org/2008/02/market-forces-part-iv-open-source-vs.html
> 2. https://blog.gardeviance.org/2008/03/saas-utility-and-clouds.html 

> "Over the past decade we have seen nearly every industry unlock innovation at scale through a single platform API that abstracts away the historical complexities inherent to that industry. **Twilio** for communications, **Stripe** for payments, **Plaid** for financial records, **Segment** for customer records, and now Mapped for IoT." -- https://blog.mapped.com/ 

> History only rhymes, and unlike productivity software, SaaS is not a single horizontal market. But there are some big clusters that seem ripe for consolidation, as well as across verticals. **ERP** in fact was an early example of functional consolidation, one that started in manufacturing and spread to other industries. The question for SaaS Universe™ inhabitants is are you a consolidator or the consolidated? -- https://www.platformonomics.com/2021/05/saas-sprawl-and-the-potential-for-market-consolidation/

> One slide which says it all. Before anyone goes "serverless is the future" ... no, "serverless is the norm" - it's just that so many are yet to realise this. Give it time, another five years or so -- https://twitter.com/swardley/status/1412001525191356418

- **Community** - https://github.com/saas-community/saas-links

- **Products** - https://stackshare.io/categories | https://www.producthunt.com/ | [APIs](https://www.api.expert/collection/enterprise-it) | 

# Open Standards

> **Software as a Service (SaaS)** - The capability provided to the consumer is to use the provider’s applications running on a cloud infrastructure. The applications are accessible from various client devices through either a thin client interface, such as a web browser (e.g., web-based email), or a program interface. The consumer does not manage or control the underlying cloud infrastructure including network, servers, operating systems, storage, or even individual application capabilities, with the possible exception of limited userspecific application configuration settings

1. [The NIST Definition of Cloud Computing](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf)

## Domains / Models

- **Identity** - [When the internet was built it, wasn’t built with essential piece of plumbing, that’s identity](https://openid.net/2016/09/27/the-foundation-of-internet-identity/)
  - OpenID Connect - https://openid.net/connect/ (https://en.wikipedia.org/wiki/List_of_OAuth_providers)
  - Finance - https://fapi.openid.net/

- **Health** - http://hl7.org/fhir/ 

- **Finance** - </>

- **Things** - **there aren't any widely adopted standard**
  - [Digital Twin](https://www.digitaltwinconsortium.org/initiatives/the-definition-of-a-digital-twin.htm)
  - [A uniform metadata schema for Buildings](https://brickschema.org/) 
  - https://www.fiware.org/developers/smart-data-models/ (https://smartdatamodels.org/index.php/new-incubated-data-models/) 

- **Platform** - **Kubernetes Resource Model**
# Build
**"Frontend":**
- https://github.com/stripe/stripe-demo-connect-roastery-saas-platform
- https://github.com/saasform/saasform
- https://github.com/saasify-sh/saasify
- https://www.onegraph.com/
 
**Backend:**
1. Domain Model 

- Health:
  - https://github.com/microsoft/fhir-server
  - https://github.com/google/fhir
- Things:
  - https://github.com/Azure/opendigitaltwins-building
  - https://github.com/FIWARE
  - https://www.eclipse.org/ditto/index.html 

2. Data Model - Define the model
Next-Gen ORM  - https://www.prisma.io/
High Code Framework based on CUE - https://www.hofstadter.io/

3. Functions
  - https://temporal.io/
  - https://wso2.com/choreo/blogs/wso2-choreo-a-platform-for-innovation/


**Infrastructure:**
- As Software - https://www.pulumi.com/docs/intro/concepts/
- As Serverless - [Well-Architected Serverless](https://www.youtube.com/watch?v=NFtZSvywRew&t=3071s)
- As Platform
  - https://twitter.com/kelseyhightower/status/935252923721793536?lang=en
  - https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources
    - https://github.com/kcp-dev/kcp
  - https://github.com/askmeegs/learn-krm
- As "Edge" - 

# Products

- **Customers** - https://www.sap.com/products/customer-identity.html |
https://www.loginradius.com/ |
https://www.okta.com/ |
https://heap.io/ |
https://www.rocketlane.com/ |
https://workos.com/ |
...

- **Auth** - https://docs.microsoft.com/en-us/azure/active-directory/develop/ | https://www.ory.sh/ | http://www.authzed.com ...
  - Providers:
    - https://oauth.io/ (120+ OAuth provider)

- **Communications** - https://www.twilio.com/iot 
https://sendgrid.com/ ...

- **Finance** - https://stripe.com/use-cases/saas https://plaid.com/ ...

- **Health** - https://azure.microsoft.com/en-us/services/azure-api-for-fhir/
https://cloud.google.com/healthcare/docs/concepts/fhir ...

- **Things** - https://eagle.io/ |
https://www.mapped.com/ |
https://www.zensors.com/ |
[Azure Digital Twins Definition Language (DTDL)](https://azure.microsoft.com/en-us/services/digital-twins/) | 
[AWS Things Graph](https://aws.amazon.com/iot-things-graph/) ...

- **Cloud** - https://www.pulumi.com/product/

  - Cloud Applications - [Oracle Cloud Applications](https://docs.oracle.com/en/cloud/saas/index.html)
  
  - Compute, Containers, Storage & Database - [Oracle Cloud Infrastructure](https://docs.oracle.com/en-us/iaas/Content/home.htm)
AWS
Azure
Google Cloud
...
 
  - Database - https://cloudwars.co/cloud-database-report/
Databricks 
| Redis Labs
| Neo4j
| Cockroach Labs
| Couchbase
| DataStax
| Firebolt
| MariaDB
| Imply
| PlanetScale
| Timescale
| 
  - Providers:
    - https://www.pulumi.com/docs/intro/cloud-providers/

# Decisions

[Visualizing technology choices - Tech Radar](https://github.com/backstage/backstage/tree/master/plugins/tech-radar)
  - **Services** - https://upmo.com/dev/radar/ | https://storage.googleapis.com/wf-techradar-prod/index.html | https://opensource.zalando.com/tech-radar/
  - **Cloud Native** - https://radar.cncf.io/

[Process - Decision Records](https://upmo.com/dev/decisions/)
  - **Architecture** - [Architecture Kata](https://github.com/team7katas/sysopsquad)
    - [UK GOV, Her Majesty's Prisons & Probation Service (HMPPS)](https://github.com/ministryofjustice/hmpps-architecture-as-code)
  - **Tech Stack** - [Shopify Tech Stack](https://stackshare.io/shopify/shopify)
  - **Lists** - [Founders Checklist / Startup Stack](https://www.notion.so/Founders-Checklist-Startup-Stack-f24d0601ffc04abfb6b5faf86098371c) / [AfterShip Ltd. - List of SaaS that we are using](https://github.com/AfterShip/SaaS) ...
