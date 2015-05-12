## Environment Required

  1. [Maven](http://maven.apache.org/) or [Gradle](http://gradle.org/)
  2. [Mercurial](http://mercurial.selenic.com/) or [Git](http://www.git-scm.com/)
  3. [JDK7+](http://www.oracle.com)

## Progress

  1. get source 
     ### by Mercurial
     ````
     hg clone -b 2.x http://hg.code.sf.net/p/dex2jar/code dex2jar-2.x
     ````
     ### by Git
     ````
     git clone -b 2.x https://github.com/pxb1988/dex2jar.git dex2jar-2.x
     ````

  2. build the project 
     ### by Maven
        
     ````
     cd dex2jar-2.x
     mvn clean package
     # if build successfull, the zip file is under dex-tools/target/
     ````

     ### by Gradle
     ````
     cd dex2jar-2.x
     gradle clean distZip
     # if build successfull, the zip file is under dex-tools/build/distributions/
     ````


# Other code mirrors

  1. Github <https://github.com/pxb1988/dex2jar>
  2. Bitbucket <https://bitbucket.org/pxb1988/dex2jar>
  3. SourceForge <https://hg.code.sf.net/p/dex2jar/code>
  4. Google Code <https://code.google.com/p/dex2jar/> *outdated*
