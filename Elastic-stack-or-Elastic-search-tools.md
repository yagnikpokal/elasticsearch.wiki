
![image](https://github.com/yagnikpokal/elasticsearch/assets/29862439/46eca6b5-3d17-4ae1-874f-e505c8662ba3)

# Kibana
- Kibana is a source-available data visualization dashboard software for Elasticsearch.
- Can create a pi chart, line chart etc
- Search engine
- Free and open source
- Full text search
- Scalable horizontal and vertical
- Inverted index
- Schema free
- Json

# Apache lucene
- Search liobrary (IR)
- Free
- Open source
- Inverted index

# Logstash
- Data processing pipeline data might be of
- log file entries
- Kafka messages
- Orders from an e-commerce site
- Chat messages
- emails
- Horizontally scalable

INPUT               -->>           logstash            -->>             output plugin (stashes)

CSV, XML, JSON                     processing                           emails. Kafka, etc

Use case

![image](https://github.com/yagnikpokal/elasticsearch/assets/29862439/cb29cc47-471f-4111-9034-9e0c0ce3e3de)

# X-pack
- Adds securities to elastic search using authentication and authorization
- Can add roles
- Used for monitoring purposes like CPU/memory usage, health of the elastic search, and kibana
- Used to notify on email or Slack if something goes wrong
- Can generate the reports and trigger notifications
- Can add a custom logos, custom texts to feel like a professional report
- Can export csv file
- Enables ML for elastic search and kibana 

Applications:
- Annormaity detection
- Forecasting


# Graph  
- Can show a related product or suggested songs etc
- Can show popular items
- Visualise the relationship with the kibana
- Works out of the box ("Plug and play")

# Elastic search query
- Written in query DSL
- Send SQL over HTTP or through the JDBC driver
![image](https://github.com/yagnikpokal/elasticsearch/assets/29862439/3fee52d9-9fd3-46e3-9c38-4ca108f77248)


# Beats
- A collection of data shippers that sends data into elastic search or log stash
- Filebeat is used to collect data from the Kafka, MySQL, PostgreSQL, Redis, Nginx, etc
- Other beats with example
![image](https://github.com/yagnikpokal/elasticsearch/assets/29862439/4e46c760-b613-4528-bb65-b12aad931633)











