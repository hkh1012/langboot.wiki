## Project Introduction

Using Langchain's ideas to build SpringBoot AI applications 。

🚩 This project does not involve fine-tuning or training the AI model, and only uses llms as the technical base to implement the relevant functions. Please refer to the relevant official documents for the use of the model。

## requirement of environment  
- java17+
- mysql5.7
- docker 
- python (only when use local llm)

## Quick Start

1. clone the repository

 `git clone https://github.com/hkh1012/langchain-springboot.git`

2. run the sql in the file 

 `init-script/db.sql`

3. install local vector db (weaviate or milvus) with docker 

 `docker-compose up -d `

4. config the llm access token or run local llm 

 application-dev.properties
 `openai.token=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

 or run the chatglm2 
 `python .\openai_api.py`

5. run Spring Boot Application

## Configuration

> openai proxy config


## User Case
