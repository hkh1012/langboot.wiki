## Project Introduction

Using Langchain's ideas to build SpringBoot AI applications 。

🚩 This project does not involve fine-tuning or training the AI model, and only uses llms as the technical base to implement the relevant functions. Please refer to the relevant official documents for the use of the model。

## Requirement
- java17+
- mysql5.7
- docker 
- python (only when use local llm)

## Quick Start

1. clone the repository

```bash
git clone https://github.com/hkh1012/langchain-springboot.git
```

2. run the sql in the file 

```sql
init-script/db.sql
```

3. install local vector db (weaviate or milvus) with docker 

```bash
docker-compose up -d
```

4. config the llm access token or run local llm 

 application-dev.properties

```java
openai.token=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

 or run the chatglm2 
```python
python .\openai_api.py
```

5. run Spring Boot Application

## Advance configuration

> openai api proxy config
This project surports two methods to proxy openai api.

first: system proxy

```java
proxy.enable=true
proxy.mode=socket
proxy.socket.host=127.0.0.1
proxy.socket.port=26001
```
second: base url
```java
proxy.enable=true
proxy.mode=socket
chain.llm.openai.baseurl=http://192.168.1.100:8080/
```

if you do not need proxy, set the `proxy.enable` to false

```java
proxy.enable=false
```

> choose llm



## User Case
