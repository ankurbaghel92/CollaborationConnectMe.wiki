#How to add Oracle JDBC driver in your Maven local repository

###1. Get Oracle JDBC Driver
####Visit Oracle website to get the Oracle JDBC driver – ojdbc6.jar or ojdbc7.jar

###2. Maven Install
####To install the Oracle jdbc drivers :

####$ mvn install:install-file -Dfile={Path/to/your/ojdbc7.jar}
      -DgroupId=com.oracle -DartifactId=ojdbc7 -Dversion=12.1.0 -Dpackaging=jar

###3. Use Below to add to the POM file

      <dependency>
      <groupId>com.oracle</groupId>
      <artifactId>ojdbc6</artifactId>
      <version>11.2.0</version>
      </dependency>