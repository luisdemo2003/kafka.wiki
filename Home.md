sns  Simple Notification Service (SNS)

 **SNS/SQ**S offers a fully managed, easy-to-use, serverless solution for asynchronous pub/sub and queuing commnunication
  app to app app to person microservices 
sqs Simple Queue Service
 
kafka: high throughput(big data time processing),  real time data streaming ,re-processinm,persistent, durable, 
kafka: durable, needs management, better for replay
sns/sqs   self managed, **fully managed**, not durable, 
sqs. message deleted once consunmed

when: **kafka  **iot streaming, real time processing , activity tracking , event sourcing(state change stored as an event)
when sns/sqs decoupling microservices, asyn task management
order: kafka (ordered in partition)    sqs (only fifo)

kafka

 **high-throughput**, persistent, real-time data streaming and complex re-processing
. Kafka acts as a durable, long-term log, whereas SNS/SQS are better for immediate, ephemeral task distribution. 
queue
finally: use kafka for retry, reprocess,high data fast,  and sns/sqs for async decoupling of microservices


**kinesis **is like kafka on aws but it is serveless fully managed, kafka is better performance.

kafka serverless?
**confluent cloud** or amazon **msk** serverless


java-produce kafka
java-consume kakfa
lambda produce kafka
lambda consume cafka

onprem
oracle?????----(kafka-connect and kakfa jdbc) --->kafka----------lambdaprocude-----kinesis-----lambdaconsumer  -----auroradb

https://www.google.com/search?q=difference+between+kafka+and+kinesis&rlz=1C1RXQR_enUS1185US1186&oq=difference+between+kafka+and+kines&gs_lcrp=EgZjaHJvbWUqBwgAEAAYgAQyBwgAEAAYgAQyBggBEEUYOTIICAIQABgWGB4yDQgDEAAYhgMYgAQYigUyBwgEEAAY7wUyBwgFEAAY7wUyCggGEAAYogQYiQXSAQg3MDcxajBqN6gCCLACAfEFuay30yVkZtQ&sourceid=chrome&ie=UTF-8#fpstate=ive&vld=cid:0623d081,vid:_I43ivfQzVw,st:68



kafka    ----kinesis ------ spark
streaming     streamin     analyzing data
better
stronger
nor managed     managed

oracle---spring-boot---kafka----lambda-----kinesis---lamda -- aws oracle aurora






