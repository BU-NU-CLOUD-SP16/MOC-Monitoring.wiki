## Installation
First install kafka and its dependence scala and zookeeper
```
sudo apt-get install -y scala
wget http://mirror.switch.ch/mirror/apache/dist/kafka/0.8.1.1/kafka_2.9.2-0.8.1.1.tgz
tar xvf kafka_2.9.2-0.8.1.1.tgz
mv kafka_2.9.2-0.8.1.1 kafka
rm kafka_2.9.2-0.8.1.1.tgz
sudo apt-get install -y zookeeper zookeeperd zookeeper-bin
```
# Configuration
The configuration files are located in `/home/ubuntu/kafka/config`. 

* `server.properties` is kafka config file
* `zookeeper.properties` is zookeeper config file

We only edit the server.properties and set the `host.name=0.0.0.0` when we test on MOC.

```
sed -i.bak 's/#host.name=localhost/host.name=monasca/g' kafka/config/server.properties
sed -i.bak 's/zookeeper.connect=localhost:2181/zookeeper.connect=monasca:2181/g' kafka/config/server.properties
```
## Running

```
nohup bin/zookeeper-server-start.sh config/zookeeper.properties &
nohup bin/kafka-server-start.sh config/server.properties &
```

## Testing
Based on this [tutorial] (http://www.bogotobogo.com/Hadoop/BigData_hadoop_Zookeeper_Kafka_single_node_single_broker_cluster.php)

```
 echo "Hello World" | ~/kafka/bin/kafka-console-producer.sh --broker-list localhost:9092 --topic MyTopic > /dev/null
~/kafka/bin/kafka-console-consumer.sh --zookeeper localhost:2181 --topic MyTopic --from-beginning
```
"Hello World" should return

## NOTE

There is a dependency, kafka-python library, that need to be installed in a version less than 1.0. We installed version 0.9.5. Follow this [tutorial](https://yaohuangportal.wordpress.com/2014/06/24/kafka-console-producer-sh-kafka_2-10-0-8-1-reported-slf4j-failed-to-load-class-org-slf4j-impl-staticloggerbinder/#comment-10).