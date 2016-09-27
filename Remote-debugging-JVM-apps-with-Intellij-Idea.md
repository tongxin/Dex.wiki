IDE remote debugging + JVM listening on dt_socket 

Use the following environment settings to launch an Java app.
SPARK_JAVA_OPTS=-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5005 

In the Intellij Idea, create a remote debug configuration then kicks off