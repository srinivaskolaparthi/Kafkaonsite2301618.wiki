Could not find or load main class org.apache.zookeeper.server.quorum.QuorumPeerMain
If you have encountered the following error:
Error: Could not find or load main class org.apache.zookeeper.server.quorum.QuorumPeerMain
It means you are using the incorrect Windows bat files. Follow the steps above to get the updated version of Windows Bat files.
-----------------------------------------------------------------------------
Error when freeing index buffer (kafka.log.OffsetIndex)
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
[2014-08-06 10:50:35,005] WARN Error when freeing index buffer (kafka.log.OffsetIndex)
java.lang.NullPointerException
        at kafka.log.OffsetIndex.kafka$log$OffsetIndex$$forceUnmap(OffsetIndex.scala:301)
        at kafka.log.OffsetIndex$$anonfun$resize$1.apply(OffsetIndex.scala:283)
        at kafka.log.OffsetIndex$$anonfun$resize$1.apply(OffsetIndex.scala:276)
        at kafka.utils.Utils$.inLock(Utils.scala:538)
        at kafka.log.OffsetIndex.resize(OffsetIndex.scala:276)
        at kafka.log.Log.loadSegments(Log.scala:157)
        at kafka.log.Log.<init>(Log.scala:64)
        at kafka.log.LogManager$$anonfun$loadLogs$1$$anonfun$apply$4.apply(LogManager.scala:118)
        at kafka.log.LogManager$$anonfun$loadLogs$1$$anonfun$apply$4.apply(LogManager.scala:113)
        at scala.collection.IndexedSeqOptimized$class.foreach(IndexedSeqOptimized.scala:34)
        at scala.collection.mutable.ArrayOps.foreach(ArrayOps.scala:38)
        at kafka.log.LogManager$$anonfun$loadLogs$1.apply(LogManager.scala:113)
        at kafka.log.LogManager$$anonfun$loadLogs$1.apply(LogManager.scala:105)
        at scala.collection.IndexedSeqOptimized$class.foreach(IndexedSeqOptimized.scala:34)
        at scala.collection.mutable.WrappedArray.foreach(WrappedArray.scala:33)
        at kafka.log.LogManager.loadLogs(LogManager.scala:105)
        at kafka.log.LogManager.<init>(LogManager.scala:57)
        at kafka.server.KafkaServer.createLogManager(KafkaServer.scala:275)
        at kafka.server.KafkaServer.startup(KafkaServer.scala:72)
        at kafka.server.KafkaServerStartable.startup(KafkaServerStartable.scala:34)
        at kafka.Kafka$.main(Kafka.scala:46)
        at kafka.Kafka.main(Kafka.scala)
Solution)You need to update the Windows bat files.

------------------------------------------------------------
Failed to load class “org.slf4j.impl.StaticLoggerBinder”
kafka-console-producer.sh (kafka_2.09-0.8.1) reported SLF4J: Failed to load class “org.slf4j.impl.StaticLoggerBinder” error as below:
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
The reason is that in the kafka libs directory, the kafka release zip file only included jar file of slf4j-api, they missed a jar file: slf4j-nop.jar, so we have to go to http://www.slf4j.org/download.html and download slf4j-1.7.7.zip, and then unzip it, copy slf4j-api-1.7.7.jar and slf4j-nop-1.7.7.jar into kafka’s libs directory. restart kafka producer again, now no error is reported.

