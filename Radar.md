A technology radar is an opinionated guide to a set of emerging technologies. The popular format originated at [Thoughtworks](https://www.thoughtworks.com/radar) and has been adopted by dozens of companies including Spotify, Zalando, AOE, Porsche and Intuit. 

The key idea is to place solutions at one of three levels:

**ADOPT** — We feel strongly that the industry should be adopting these items. We use them when appropriate in our projects. 

Technologies we have high confidence in to serve our purpose, also in large scale. Technologies with a usage culture in production environment, low risk and recommended to be widely used.

**TRIAL** —  Worth pursuing. It’s important to understand how to build up this capability. Enterprises can try this technology on a project that can handle the risk. 

Technologies that we have seen work with success in project work to solve a real problem; first serious usage experience that confirm benefits and can uncover limitations. TRIAL technologies are slightly more risky; some engineers in our organization walked this path and will share knowledge and experiences.

**ASSESS** — Worth exploring with the goal of understanding how it will affect your enterprise. 

Technologies that are promising and have clear potential value-add for us; technologies worth to invest some research and prototyping efforts in to see if it has impact. ASSESS technologies have higher risks; they are often brand new and highly unproven in our organization. You will find some engineers that have knowledge in the technology and promote it, you may even find teams that have started a prototyping effort.

**HOLD** — Proceed with caution. 

Technologies not recommended to be used for new projects. Technologies that we think are not (yet) worth to (further) invest in. HOLD technologies should not be used for new projects, but usually can be continued for existing projects.

### TRIAL

1. SRE - https://www.datadoghq.com/ | 
2. Collaboration - https://miro.com/ | https://www.smartsheet.com/ | https://www.productplan.com/ | 
3. Design - https://zeplin.io/ | https://www.adobe.com/ | 
4. Security - https://www.blackducksoftware.com/ | https://neuvector.com/ | 

### ASSESS

1. [Platform Ecosystem](https://github.com/gneisstech/bedrock/issues/33)
2. https://www.microsoft.com/en-us/microsoft-viva/overview | 
3. https://www.notion.so/ | https://www.atlassian.com/ | 
4. https://www.figma.com/ | 
5. https://lightstep.com/ | https://www.honeycomb.io/ | 
6. https://octopus.com/ | https://www.jetbrains.com/space/ | https://github.com/features | https://about.gitlab.com/releases/gitlab-com/#container-scanning-engine-clair

----

* Public Technology Radars: 
  * https://radar.cncf.io/ - CNCF is home to over 70 of the fastest growing open source infrastructure projects, including Kubernetes, Prometheus and Envoy, as part of the Linux Foundation.
    * https://www.oicheryl.com/2021/03/23/10-predictions-for-cloud-native-in-2021-the-devops-conference/ 
  * https://upmo.com/dev/radar/
  * https://github.com/zalando/tech-radar
  * https://storage.googleapis.com/wf-techradar-prod/index.html
  
## APIs
 * [History of APIs](https://history.apievangelist.com/) 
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
 
  * RBAC - https://puppet.com/docs/pe/2021.2/rbac-api.html
 
## Auth

### Identity Platforms
  * [AWS Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-identity-federation.html)
  * [Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/)
  * [Google Cloud](https://cloud.google.com/identity-platform)
  * [Okta / Auth0](https://auth0.com/intro-to-iam/)

## Data

### IoT
Smart Data Models - Digital Twins represent **connected things** like tools, cars, machines, sensors, and other web-enabled things in the cloud in a reusable and abstracted way, an explorer https://github.com/Azure-Samples/digital-twins-explorer

* Personal
  * [IoT devices, cloud platforms, Machine Learning & Office API's](https://www.youtube.com/watch?v=u5oTz1e5qqE) 

* Autonomous
  * https://www.youtube.com/watch?v=E-JHrt73R-4 (https://github.com/carla-simulator/carla)

* Buildings
  * [Smart Building - 6 real buildings, Brick Schema Open-source ontology for building assets, subsystems and data](https://brickschema.org/get-started) 
  * [Smart Building - Bosch Singapore campus: smart building concept turned reality](https://www.youtube.com/watch?v=n5aTeQkBBew)
  * [Smart Building - Google Using Cloud IoT and AI ](https://www.youtube.com/watch?v=Zz6jkLYkzSQ)
  * [Smart Retail - How Walmart Leverages IoT to Keep Your Ice Cream Frozen](https://corporate.walmart.com/newsroom/2021/01/14/how-walmart-leverages-iot-to-keep-your-ice-cream-frozen)

* Robotics
  * https://aws.amazon.com/blogs/opensource/aws-deepracer-is-now-open-source-and-ready-to-hit-the-road-with-ros-2/

* Planet
  * https://www.overstory.ai/ | https://www.amazon.science/latest-news/creating-a-digital-twin-of-the-earth-with-computer-vision  

* https://brickschema.org/
* https://project-haystack.org/
* https://rise.cs.berkeley.edu/projects/xbos/     
* https://github.com/Azure/opendigitaltwins-dtdl
* https://docs.aws.amazon.com/thingsgraph/latest/ug/iot-tg-whatis.html

* Buildings
  * Google - https://cloud.google.com/iot-core 
    * https://github.com/google/digitalbuildings 
    * https://linkedbuildingdata.net/ldac2020/files/presentations/LDAC2020_IND6_CharbelKaed.pdf
  * Azure - https://docs.microsoft.com/en-us/azure/digital-twins/
    * https://techcommunity.microsoft.com/t5/internet-of-things/realestatecore-a-smart-building-ontology-for-digital-twins-is/ba-p/1914794
    * https://azure.microsoft.com/en-us/blog/azure-digital-twins-now-generally-available-create-iot-solutions-that-model-the-real-world/ 
    * https://github.com/Azure?q=digital&type=&language=&sort=
 
* Carnegie Mellon University (CMU) Software Engineering Institute (SEI) key emerging technologies 2020 https://resources.sei.cmu.edu/library/asset-view.cfm?assetid=650822
1. Advanced computing
2. The Smarter edge
3. Digital twins
4. AI
5. Extended reality
6. Data privacy, trust, ethics

* Curated Digital Twin Knowledge Repository - https://digitaltwin.io/

* https://www.cloudflight.io/expert-views/learnings-from-the-digital-twins-data-architecture-of-tesla-40097/
  
* https://anylog.co/ | http://dbmsmusings.blogspot.com/2019/12/its-time-to-rethink-how-we-share-data.html

![Linux Foundation](https://www.edgexfoundry.org/cmsfiles/image/Platform/edgex-focused-at-the-iot-edge-2.jpg)
* [Open Source EdgeX Foundry](https://docs.edgexfoundry.org/1.3/)
  * 5G - https://en.wikipedia.org/wiki/5G
  * MQTT - https://mqtt.org/
  * BACNET - http://www.bacnet.org/
    * https://www.automatedbuildings.com/news/apr20/articles/S4group/200324105101s4.html
  * BLE - https://en.wikipedia.org/wiki/Bluetooth_Low_Energy
  * ZIGBEE - https://zigbeealliance.org/
  * MODBUS - https://modbus.org/ 
* Sensors for Web - https://web.dev/generic-sensor/

## Cloud & Edge

* Nvidia is building a giant virtual ‘metaverse’ of the world, with ‘digital twins’ of cars, cities, and people - https://finance.yahoo.com/news/nvidia-building-giant-virtual-metaverse-115216046.html

> "distinction between physical and digital will disappear" 
> https://www.admcloudtech.com/2021/04/06/amazon-cto-aws-will-erase-the-line-between-physical-and-digital/ 

- https://www.cncf.io/blog/

- Linux Foundation - [LF Edge](https://www.linuxfoundation.org/en/press-release/the-linux-foundation-launches-new-lf-edge-to-establish-a-unified-open-source-framework-for-the-edge/)
  * https://stateoftheedge.com/
    * https://wiki.lfedge.org/display/LE/LF+Edge
    * https://github.com/lf-edge/edge-containers
    * https://www.edgexfoundry.org/software/platform/

  * [LF AI & Data](https://lfaidata.foundation/)
  
- Kube
  * https://docs.google.com/document/d/1We-pRDV9LDFo-vd9DURCPC5-Bum2FvjHUGZ1tacGmk8/edit#

## Telemetry

* What is OpenTelemetry? - https://opentelemetry.lightstep.com/
* Specification - https://github.com/open-telemetry/opentelemetry-specification
* Microservices - https://github.com/lightstep/hipster-shop#see-telemetry-data-in-lightstep

## SRE

- [Public Post-mortems](https://github.com/danluu/post-mortems)

- [Template](https://sre.google/sre-book/example-postmortem/)

- [Status Pages](https://marquez.co/statusfy?ref=aceforth)

- https://cloud.google.com/blog/products/operations/on-the-road-to-sre-with-cloud-operations-sandbox

## Developer Experience Products

* **Application centric** approach- https://kubevela.io/
* **Open Software Design** - [Upmo Dev](https://upmo.com/dev/)
-> Suggest reading [full thread from Upmo CTO](https://twitter.com/ceilfors/status/1313783840029192193)
* **Data**, a lot of going on - https://www.amundsen.io/ ; https://dagster.io/ ; </>
* Backstage, An open platform for building **developer portals** - https://engineering.atspotify.com/2020/09/24/cloud-native-computing-foundation-accepts-backstage-as-a-sandbox-project/ 
Backstage, needs TypeScript
  * 1 yr. Anniversary https://engineering.atspotify.com/2021/03/16/happy-birthday-backstage-spotifys-biggest-open-source-project-grows-up-fast/
  * Adopting -> https://backstage.io/blog/2021/05/20/adopting-backstage
  * Adoption -> https://github.com/backstage/backstage/blob/master/ADOPTERS.md
  * Plugins -> https://backstage.io/plugins
  * SaaS Platform -> https://roadie.io/

* GitHub - https://githubuniverse.com/ & https://github.com/features
* GitLab - https://about.gitlab.com/company/#about-us
* Sourcegraph, universal **code search** - https://about.sourcegraph.com/about/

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
  * https://www.moment.dev/, Any relation to Open Source [Clutch?](https://clutch.sh/docs/about/what-is-clutch?)

- https://hub.tekton.dev/ 
- https://gitlab.comwork.io/oss/tekton-task-images 
 
**Security Policy** 

**Environments**

Dev Like https://dev.to/jgoux/preview-environments-per-pull-request-using-aws-cdk-and-github-actions-bfi | https://www.gitpod.io/ ?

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

* Protocol Buffers - https://buf.build/
* Docs & Changes - https://useoptic.com/
* Viz - https://www.akitasoftware.com/

**GraphQL:** 

- A Thread about coupling concerns around GraphQL implementations https://twitter.com/samnewman/status/1346749556583780352 
- https://the-guild.dev/
- https://thegraph.com/ 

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

**Registry**

With [Helm 3](https://helm.sh/blog/helm-3-released/) the storage backend is [changing](https://helm.sh/blog/helm-3-preview-pt3/) to container registries. 

- [Artifact Hub](https://artifacthub.io/) is the official Helm charts repository.
- [Azure container registry](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-helm-repos) can be used as a host for Helm chart repositories.
- GitHub has added beta support for storing and managing public and private Helm Charts in the GitHub Container Registry to their roadmap for [Q2 2021](https://github.com/github/roadmap/projects/1).
  * https://gitlab.com/gitlab-org/charts/gitlab/-/blob/master/doc/architecture/architecture.md
  * https://charts.gitlab.io/ | https://docs.gitlab.com/charts/  
 
Security
- https://github.com/aquasecurity/trivy#table-of-contents 
- https://github.com/aquasecurity/starboard 

**2. Kubernetes** 

- https://www.cncf.io/sandbox-projects/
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

**5. Views** 

* [Explore assets and their relationships across your technical infrastructure.](https://github.com/lyft/cartography)

Going back to a movie clip [**The Matrix**](https://www.youtube.com/watch?v=aVLexf_dyCM) (prepared for education & learning purposes)
> Neo: This...this isn't real?
> Morpheus: What is real. How do you define real? If you're talking about what you can feel, what you can smell, what you can taste and see, then real is simply electrical signals interpreted by your brain. This is the world that you know. The world as it was at the end of the twentieth century. It exists now only as part of a neural-interactive simulation that we call the Matrix. You've been living in a dream world, Neo. This is the world as it exists today....
