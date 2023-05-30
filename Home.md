This is the wiki for Brain Trust, the core platform. Specific apps packaged to work on Brain Trust have their own wikis:
- [braintrust_hosting_automatic1111 wiki](https://github.com/ManyHands/braintrust_hosting_automatic1111/wiki)

This is an introduction to working with the open source AI-powered franchise content generation tools as adopted at Many Hands, which are collectively labeled under the moniker “BrainTrust.” Various open source tools have been curated and containerized to make running and scaling tools as easy as possible. The initial deploy target of these Docker images is [Amazon Elastic Container Service](https://aws.amazon.com/ecs/).

BrainTrust itself is licensed under the Apache 2.0 license. Some of the applications packaged to run on BrainTrust have their own separate license. See those separate repositories and the associated licenses for more details.

The tools initially made to work on BrainTrust were all Stable Diffusion based tools. Open source large language models were the next type of tool adopted. It seems pretty clear that other tools which are not based on Stable Diffusion will eventually get adopted as well, but no work has started on that as of 2023-05-22.

In order to constrain the scope of work, the early versions of BrainTrust are being developed to work specifically on AWS. If you do not already have an AWS accounts, see [[Set Up AWS Account]].