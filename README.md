# Ionut Banu

Senior Java developer in Bucharest, Romania. I build backend and stream-processing systems, mostly with Java, Spring Boot, Kafka, Flink and AWS.

I've worked in Java since 2017, on data platforms, financial products and retail software.

## Work

- **RWS** (2023 to now): real-time data pipelines with Flink and Kafka, and data warehousing for reporting and analytics. More recently, cloud reporting on AWS and tooling for AI assistants.
- **GoHenry** (2021 to 2023): built payment links that let relatives contribute to a child's Junior ISA, using Spring Boot, MySQL and RabbitMQ.
- **American Greetings** (2017 to 2021): helped design and build a mobile solution for UK merchandisers, with Spring Boot, Couchbase and Kubernetes on AWS. Also worked on an object detection proof of concept that identified greeting cards on retail displays with 90% precision.

## Projects

**[scope-tracer](https://github.com/ionut-banu/scope-tracer)** · Java, JFR, Byte Buddy<br>
Shows what Java structured concurrency is doing: which tasks ran, which failed, and what got cancelled as a result. It attaches as a Java agent, so your code doesn't change. Published on [Maven Central](https://central.sonatype.com/artifact/com.ionutbanu/scope-tracer-core). [See example reports](https://ionut-banu.github.io/scope-tracer/gallery/).

**[us-flight-delay-pipeline](https://github.com/ionut-banu/us-flight-delay-pipeline)** · Terraform, Kestra, dbt, BigQuery<br>
Batch pipeline on Google Cloud that turns more than 21 million US flight records into delay and cancellation trends. [See the dashboard](https://lookerstudio.google.com/s/nM7VK6DLLXI).

**[health-performance-rag](https://github.com/ionut-banu/health-performance-rag)** · Python, pgvector, Streamlit<br>
Answers health and performance questions from 337 podcast episodes, citing the episode and timestamp. Combining hybrid search with re-ranking nearly doubled the top-1 hit rate of keyword search (0.17 to 0.33).

**[rulesmith](https://github.com/ionut-banu/rulesmith)** · Python, FastAPI, HTMX<br>
Web app that checks recurring CSV, JSON and Parquet files against reusable rules and tracks data quality over time.

In progress: **[historian](https://github.com/ionut-banu/historian)**, a SQL query engine over git history, tested by comparing its results with SQLite's.

The flight pipeline, the podcast RAG app and rulesmith were my final projects for DataTalks.Club's [Data Engineering](https://certificate.datatalks.club/dezoomcamp/2026/c7594a40338715380f9cc8f7a7e4015cbf654bc3.pdf), [LLM](https://certificate.datatalks.club/llm-zoomcamp/2026/c7594a40338715380f9cc8f7a7e4015cbf654bc3.pdf) and [AI Dev Tools](https://certificate.datatalks.club/ai-dev-tools/2026/c7594a40338715380f9cc8f7a7e4015cbf654bc3.pdf) Zoomcamps (links go to the certificates).

## Tools I use

- **Backend:** Java, Spring Boot, Python, FastAPI
- **Data and streaming:** Kafka, Flink, PostgreSQL, MySQL, Redshift, Glue, BigQuery, dbt
- **Infrastructure:** AWS, Kubernetes, Docker, Terraform

## Research

I have a master's degree in Complex Systems from Politehnica University of Bucharest, and co-authored two papers:

- [Predictive Agent-Based Crowd Model Design Using Decentralized Control Systems](https://doi.org/10.1109/JSYST.2022.3188339), IEEE Systems Journal, 2022
- [Control System Design for Unicycle Robots Using Genetic Algorithms with Pareto Immunization](https://doi.org/10.1109/CSCS.2019.00016), CSCS 2019

## Contact

[Website](https://ionutbanu.com) · [LinkedIn](https://linkedin.com/in/ionut-banu-929772120) · [Medium](https://ionutbanu.medium.com/)
