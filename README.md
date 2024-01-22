# Awesome Data Science Lead [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for senior Data Scientists, ML Engineers, and Tech Leads.

Resources focused on leadership, system design, MLOps, and career growth. For practitioners transitioning from IC to lead roles or scaling their impact.

## Contents

- [Leadership & Management](#leadership--management)
  - [Team Building](#team-building)
  - [Technical Leadership](#technical-leadership)
  - [Stakeholder Management](#stakeholder-management)
- [ML System Design](#ml-system-design)
  - [Architecture Patterns](#architecture-patterns)
  - [Scalability](#scalability)
  - [Design Documents](#design-documents)
- [MLOps & Production](#mlops--production)
  - [CI/CD for ML](#cicd-for-ml)
  - [Monitoring & Observability](#monitoring--observability)
  - [Feature Stores](#feature-stores)
  - [Model Serving](#model-serving)
- [Data Strategy](#data-strategy)
  - [Data Governance](#data-governance)
  - [Data Quality](#data-quality)
  - [Data Mesh](#data-mesh)
- [Career Development](#career-development)
  - [Staff+ Engineering](#staff-engineering)
  - [Interview Preparation](#interview-preparation)
  - [Compensation](#compensation)
- [Books](#books)
- [Newsletters & Blogs](#newsletters--blogs)
- [Communities](#communities)

---

## Leadership & Management

### Team Building

- [The Manager's Path](https://www.oreilly.com/library/view/the-managers-path/9781491973882/) - Guide for tech leaders from IC to CTO.
- [An Elegant Puzzle](https://lethain.com/elegant-puzzle/) - Systems thinking for engineering management.
- [Engineering Management for the Rest of Us](https://www.engmanagement.dev/) - Practical guide for new engineering managers.
- [How to Hire Data Scientists](https://eugeneyan.com/writing/how-to-hire/) - Framework for hiring in DS/ML.
- [Building Machine Learning Teams](https://building-ml-teams.gumroad.com/) - Structuring ML teams for impact.

### Technical Leadership

- [Staff Engineer](https://staffeng.com/) - Paths and archetypes for Staff+ engineers.
- [The Staff Engineer's Path](https://www.oreilly.com/library/view/the-staff-engineers/9781098118723/) - Technical leadership beyond the management track.
- [Tech Lead Expectations](https://docs.google.com/document/d/1kngKHUCS0DHNvZAO8PfkcsTD4Mq7b11L09RIaVpQnwI/) - Google's Tech Lead role definition.
- [Principal Engineering Community](https://principalengineeringcommunity.github.io/) - Resources for principal engineers.
- [Leading Without Authority](https://leaddev.com/leaddev-live/leading-without-authority) - Influence without direct reports.

### Stakeholder Management

- [Communicating ML to Business](https://eugeneyan.com/writing/communicating-ml-to-biz/) - Translating technical to business value.
- [Writing Technical Design Docs](https://engineering.squarespace.com/blog/2019/the-power-of-yes-if) - Documentation for buy-in.
- [Saying No](https://blog.alexmaccaw.com/how-to-say-no/) - Setting boundaries and priorities.
- [Managing Up](https://larahogan.me/blog/manage-up/) - Building relationships with leadership.
- [Running Effective Meetings](https://shopify.engineering/running-effective-meetings) - Meeting facilitation for leads.

---

## ML System Design

### Architecture Patterns

- [Machine Learning System Design](https://github.com/chiphuyen/machine-learning-systems-design) - Chip Huyen's ML system design guide.
- [ML Design Patterns](https://www.oreilly.com/library/view/machine-learning-design/9781098115777/) - Reusable solutions for ML challenges.
- [Designing ML Systems](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) - Production ML architecture.
- [Google ML Best Practices](https://developers.google.com/machine-learning/guides/rules-of-ml) - Rules of ML from Google.
- [Full Stack Deep Learning](https://fullstackdeeplearning.com/) - End-to-end ML project lifecycle.

### Scalability

- [Scaling Machine Learning](https://www.uber.com/blog/scaling-machine-learning-platform/) - Uber's ML platform scaling journey.
- [Building Scalable ML Pipelines](https://netflixtechblog.com/distributed-time-travel-for-feature-generation-389cccdd3907) - Netflix's feature generation at scale.
- [ML Infrastructure at Stripe](https://stripe.com/blog/railyard-training-models) - Training models at Stripe scale.
- [LinkedIn's ML Platform](https://engineering.linkedin.com/blog/2019/01/scaling-machine-learning-productivity-at-linkedin) - Scaling ML productivity.
- [Airbnb's ML Infrastructure](https://medium.com/airbnb-engineering/machine-learning-infrastructure-in-2020-50fb8acfdf42) - ML infra evolution.

### Design Documents

- [Design Doc Template - ML](https://github.com/eugeneyan/ml-design-docs) - Template for ML design documents.
- [Technical Design at Spotify](https://engineering.atspotify.com/2022/04/writing-a-design-doc/) - Spotify's design doc process.
- [Architecture Decision Records](https://adr.github.io/) - Documenting architecture decisions.
- [RFC Process](https://blog.pragmaticengineer.com/rfcs-and-design-docs/) - Using RFCs for technical proposals.

---

## MLOps & Production

### CI/CD for ML

- [MLOps Guide](https://ml-ops.org/) - Comprehensive MLOps resource.
- [CD4ML](https://martinfowler.com/articles/cd4ml.html) - Continuous Delivery for ML.
- [ML Testing](https://madewithml.com/courses/mlops/testing/) - Testing strategies for ML systems.
- [DVC](https://dvc.org/) - Version control for ML projects.
- [Great Expectations](https://greatexpectations.io/) - Data validation framework.

### Monitoring & Observability

- [ML Monitoring](https://christophergs.com/machine%20learning/2020/03/14/how-to-monitor-machine-learning-models/) - Complete guide to ML monitoring.
- [Data Drift Detection](https://evidentlyai.com/) - Open-source ML monitoring.
- [Arize AI](https://arize.com/blog/) - ML observability resources.
- [WhyLabs](https://whylabs.ai/blog) - AI observability insights.
- [Monitoring ML in Production](https://arxiv.org/abs/2111.13075) - Academic perspective on ML monitoring.

### Feature Stores

- [Feast](https://feast.dev/) - Open-source feature store.
- [Feature Store for ML](https://www.featurestore.org/) - Feature store comparison and resources.
- [Uber's Feature Store](https://eng.uber.com/michelangelo-machine-learning-platform/) - Michelangelo feature store.
- [Spotify's Feature Store](https://engineering.atspotify.com/2021/03/building-a-feature-store/) - Building a feature store at Spotify.
- [Feature Store Design](https://medium.com/data-for-ai/feature-stores-for-ml-part-1-what-why-and-how-73a2a8e5b5d4) - Feature store design considerations.

### Model Serving

- [BentoML](https://www.bentoml.com/) - ML model serving framework.
- [TensorFlow Serving](https://www.tensorflow.org/tfx/guide/serving) - Production model serving.
- [Triton Inference Server](https://developer.nvidia.com/nvidia-triton-inference-server) - NVIDIA's inference server.
- [Seldon Core](https://www.seldon.io/tech/products/core/) - Kubernetes-native model serving.
- [KServe](https://kserve.github.io/website/) - Serverless inference on Kubernetes.

---

## Data Strategy

### Data Governance

- [Data Governance Fundamentals](https://www.oreilly.com/library/view/data-governance/9781492063483/) - O'Reilly data governance guide.
- [Data Catalogs Comparison](https://atlan.com/data-catalog-comparison/) - Comparing data catalog tools.
- [DataHub](https://datahubproject.io/) - LinkedIn's open-source metadata platform.
- [Apache Atlas](https://atlas.apache.org/) - Data governance and metadata framework.
- [Amundsen](https://www.amundsen.io/) - Lyft's data discovery platform.

### Data Quality

- [Data Quality at Airbnb](https://medium.com/airbnb-engineering/data-quality-at-airbnb-870d03080469) - Airbnb's data quality journey.
- [dbt](https://www.getdbt.com/) - Data transformation and testing.
- [Soda](https://www.soda.io/) - Data quality testing.
- [Monte Carlo](https://www.montecarlodata.com/blog/) - Data observability resources.
- [Elementary](https://www.elementary-data.com/) - dbt-native data observability.

### Data Mesh

- [Data Mesh](https://www.oreilly.com/library/view/data-mesh/9781492092384/) - Zhamak Dehghani's data mesh book.
- [Data Mesh Architecture](https://martinfowler.com/articles/data-mesh-principles.html) - Martin Fowler on data mesh.
- [Data Mesh in Practice](https://www.datamesh-architecture.com/) - Practical data mesh resources.
- [Data Products](https://www.thoughtworks.com/insights/blog/data-products) - Building data products.

---

## Career Development

### Staff+ Engineering

- [StaffEng](https://staffeng.com/stories) - Stories from Staff+ engineers.
- [Progression.fyi](https://progression.fyi/) - Career ladders from various companies.
- [Levels.fyi Engineering Levels](https://www.levels.fyi/blog/swe-level-framework.html) - Understanding engineering levels.
- [Staff Engineer Archetypes](https://staffeng.com/guides/staff-archetypes) - Four Staff engineer archetypes.
- [Getting to Principal](https://www.linkedin.com/pulse/navigating-path-principal-engineer-tips-engineers-christian-tucker/) - Path to Principal Engineer.

### Interview Preparation

- [ML System Design Interview](https://www.educative.io/courses/machine-learning-system-design) - ML system design course.
- [Grokking ML Interview](https://www.educative.io/courses/grokking-the-machine-learning-interview) - ML interview preparation.
- [Data Science Interview Questions](https://github.com/alexeygrigorev/data-science-interviews) - Comprehensive DS interview prep.
- [System Design Primer](https://github.com/donnemartin/system-design-primer) - System design fundamentals.
- [ML Interview Questions](https://github.com/khangich/machine-learning-interview) - ML interview study guide.

### Compensation

- [Levels.fyi](https://www.levels.fyi/) - Tech compensation database.
- [Blind](https://www.teamblind.com/) - Anonymous tech professional community.
- [Negotiating Offers](https://www.kalzumeus.com/2012/01/23/salary-negotiation/) - Salary negotiation tactics.
- [Equity Compensation](https://www.holloway.com/g/equity-compensation) - Understanding startup equity.
- [Compensation Philosophy](https://blog.pragmaticengineer.com/software-engineering-salaries-in-the-netherlands-and-europe/) - European tech salaries.

---

## Books

### Leadership
- **The Manager's Path** - Camille Fournier
- **An Elegant Puzzle** - Will Larson
- **Team Topologies** - Matthew Skelton, Manuel Pais
- **Accelerate** - Nicole Forsgren, Jez Humble, Gene Kim

### Technical
- **Designing Machine Learning Systems** - Chip Huyen
- **Machine Learning Engineering** - Andriy Burkov
- **Building Machine Learning Powered Applications** - Emmanuel Ameisen
- **Reliable Machine Learning** - Cathy Chen et al.

### Strategy
- **Data Mesh** - Zhamak Dehghani
- **The Data Warehouse Toolkit** - Ralph Kimball
- **Fundamentals of Data Engineering** - Joe Reis, Matt Housley

---

## Newsletters & Blogs

- [Eugene Yan](https://eugeneyan.com/) - Applied ML and data science.
- [Chip Huyen](https://huyenchip.com/blog/) - ML systems and career.
- [The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/) - Tech leadership and engineering.
- [MLOps Community](https://mlops.community/) - MLOps resources and community.
- [Lenny's Newsletter](https://www.lennysnewsletter.com/) - Product and growth.
- [Data Engineering Weekly](https://www.dataengineeringweekly.com/) - Data engineering news.
- [The Batch](https://www.deeplearning.ai/the-batch/) - Andrew Ng's AI newsletter.
- [Last Week in AI](https://lastweekin.ai/) - AI research roundup.

---

## Communities

- [MLOps Community](https://mlops.community/slack/) - Slack community for MLOps practitioners.
- [Data Talks Club](https://datatalks.club/) - Data community with courses and events.
- [Locally Optimistic](https://locallyoptimistic.com/) - Analytics and data leadership.
- [Data Engineering Discord](https://invite.gg/dataengineering) - Data engineering community.
- [Rands Leadership Slack](https://randsinrepose.com/welcome-to-rands-leadership-slack/) - Engineering leadership community.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [Hasan Halacli](https://www.halacli.com/) has waived all copyright and related or neighboring rights to this work.

## Author

**Hasan Halacli** - [Website](https://www.halacli.com/) · [GitHub](https://github.com/hasanhalacli)
