### Hi, I'm Indiana 👋

Master's student in Engineering (MSE, HES-SO), specialising in **cybersecurity**, with a strong interest in **cloud computing and applied AI**.

- Cybersecurity: securing systems and infrastructure
- Cloud: building and securing deployments on AWS, Azure and Google Cloud
- AI: machine learning for security, and LLMs for monitoring and root-cause analysis
- Automation: building real workflows with Claude Code
- indiana.berney@emaster.hes-so.ch

#### Featured projects

**[phishing-url-detector](https://github.com/indianaBerney/phishing-url-detector)**: a machine learning API that flags phishing URLs, trained with scikit-learn on 235,000 URLs and deployed on Google Cloud Run, with the model in Cloud Storage. The full-URL model reached 99.6% test accuracy but flagged every real legitimate URL with a path as phishing: I traced this to biases in the dataset and served a domain-only model that generalises better. Least-privilege service account, private bucket, non-root container. [Live demo](https://phishing-url-detector-752111515663.europe-west6.run.app/docs)

**[k8s-ai-monitoring](https://github.com/indianaBerney/k8s-ai-monitoring)**: an AI assistant that answers natural-language questions about a Kubernetes cluster ("How healthy is my cluster?", "Why is this pod crashing?"). It collects evidence from Prometheus, Loki and the Kubernetes API, then asks an LLM (Amazon Bedrock) to write a diagnosis. It found the correct root cause in 6 out of 6 test scenarios. Built with security in mind: read-only RBAC, IAM role instead of access keys, no secrets in Git, services reachable only through an SSH tunnel.

**[moodle-planner](https://github.com/indianaBerney/moodle-planner)**: turns my Moodle deadlines into a study schedule. Claude (headless Claude Code) estimates the workload and plans sessions around my classes and appointments, Python validates every plan, and the result is exported to my calendar. It learns from my real working time. Private data stays out of Git, and Claude only gets the minimum it needs.

#### Cloud course labs (private repositories)

These labs were done in groups for the CloudSys course (MSE). Their repositories belong to the course organisation and stay private, but I'm happy to walk through them on request.

- **RAG chatbot on AWS**: a chatbot that answers questions from a set of PDF documents. Embeddings with Amazon Bedrock (Titan), vector search with OpenSearch, chat with Claude. Deployed twice to compare approaches: on an EC2 instance, then as a Docker container on ECS with a load balancer and HTTPS, including a cost comparison.
- **Infrastructure as Code**: deploying the same infrastructure with AWS CloudFormation and OpenTofu (Terraform). Change sets, drift detection and repair, rollback behaviour, and testing locally against an AWS emulator before deploying a security group to AWS.
- **Circuit Breaker on Kubernetes**: NGINX Plus as a circuit breaker in front of a service, with active health checks and a fallback service. Observed the closed and open states, and the blind window of the health check.
