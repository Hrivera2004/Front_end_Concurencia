[README.txt](https://github.com/user-attachments/files/22354025/README.txt)
Asegurar de cambiar variables globales a sus propios filepaths donde tenga cada dependencia[HADOOP, YARN, SPARK] 
Tener el directorio "~/wordfreq/" 
Asegurar que el Hadoop jar ejecutable este creado sino irse a directorio donde tenga el Proyecto java y el pom.xml y realizer "mvn clean package" para generarlo

crear archivo "env.sh" y luego modificarlo a que se vuelva una script ejecutables con "chmod +x ~/env.sh" 

Ejemplo archivo env.sh
# Hadoop environment setup
export HADOOP_HOME=/usr/local/hadoop
export HADOOP_INSTALL=$HADOOP_HOME
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export YARN_HOME=$HADOOP_HOME
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
export SPARK_HOME=/home/hriverav/spark/spark-3.5.6-bin-hadoop3-scala2.13
export PATH=$SPARK_HOME/bin:$SPARK_HOME/sbin:$PATH
export PYSPARK_PYTHON=python3
export PYTHONPATH=$SPARK_HOME/python:$SPARK_HOME/python/lib/py4j-0.10.9.7-src.zip:$PYTHONPATH


exec "$@"

