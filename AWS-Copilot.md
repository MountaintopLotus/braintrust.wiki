AWS Copilot is the main interface to BrainTrust v1.x.x. [AWS Copilot](https://aws.amazon.com/containers/copilot/) is a "command line interface for containerized applications" running on AWS (only).

(AWS Copilot is not to be confused with GitHub Copilot; AWS Copilot was launched at re:Invent 2020.)

Although BrainTrust is architected with Docker as its platform, for v1.x.x BrainTrust is unabashedly an AWS only beast. As such, AWS Copilot is a great tool. By nature, that means BrainTrust runs on ECS, not EKS (well, not in v1.x.x).

## AWS Copilot Primers

To wrap your head around AWS Copilot, consider staring with the following YouTube videos:
1. [AWS re:Invent 2020: AWS Copilot: Simplifying container development](https://www.youtube.com/watch?v=EqW--TKQ_PQ&ab_channel=AWSEvents) (2020-12)
    > CON 202 – AWS Copilot: Simplifying container development, Efe Karakus, Sr Software Dev Engineer  
    > The hard part is done. You and your team have spent weeks poring over pull requests, building microservices and containerizing them. Congrats! But what do you do now? How do you get those services on AWS? How do you manage multiple environments? How do you automate deployments? AWS Copilot is a new command line tool that makes building, developing, and operating containerized applications on AWS a breeze. In this session, learn how AWS Copilot can help you and your team manage your services and deploy them to production, safely and delightfully.

2. [AWS Copilot, what's new in the CLI for containers](https://www.youtube.com/watch?v=Pc3sG6dUl5o&ab_channel=ContainersfromtheCouch) (2022-10)
3. [AWS Copilot CLI - 1.27 release](https://www.youtube.com/watch?v=54XAoS4vq2c&ab_channel=ContainersfromtheCouch) (2023-04)