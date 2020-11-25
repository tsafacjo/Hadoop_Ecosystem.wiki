Hive



Export data frame a table into hdfs 
command : INSERT OVERWRITE DIRECTORY 'hdfs target directory' select * from  target_table;

this command export the data with .deflate extension which is some kind of compress format 