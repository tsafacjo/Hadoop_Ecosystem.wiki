Welcome to the Hadoop_Ecosystem wiki!



When  working on Hadoop Ecosystem there is a basic knowledge  that you shoudl keep in mind.

This project aims to list somes.



## Hadoop 
   when talking about hadoop there is often a misconception about what it's.
   Early in his creation hadoop includes both enginer processing calls hadoop mapreduce and hdfs  for hadoop  distributed filed system
   

  with the recent evolution Apache spark has grown as a more suitable solution for all batch job.

## Hive 


## Spark   
      Threre are some reccurent operations that you should often do.
 
      Repartition   df.repartition(Nb_partitions,column_partition) # if there is no specific Nb_partition by default it's will be 200.

 
     To connect spark to Hive we need to use HIVE DATAWAREHOUSE CONNECTOR (HWC), for this purpose , you should send precise some options weither in the spark-submit or spark-shell(pyspark) console 

if you're using HortonWorks DISTRIBUTION you should have something like this 

   spark-submit or  spark-shell or 
   
  pyspark  --master yarn  --jars /usr/hdp/current/hive_warehouse_connector/hive-warehouse-connector-assembly-1.0.0.3.1.5.0-152.jar \
 --py-files  /usr/hdp/current/hive_warehouse_connector/pyspark_hwc-1.0.0.3.1.5.0-152.zip


   Then in your programm you should  have

          from pyspark_llap import HiveWarehouseSession

           hive = HiveWarehouseSession.session(self.spark_session).build()

           data_frame =  hive.execute("your query")
  



     xml-file to process xml files with spark, you can use spark-xml.

 









 


