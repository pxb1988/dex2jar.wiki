## Environment Required

  1. [Maven](http://maven.apache.org/)
  2. [Mercurial](http://mercurial.selenic.com/)
  3. [JDK6+](http://www.oracle.com)

## Progress

  1. get source from googlecode 
        
        # clone new hg repository from googlecode
        hg clone http://hg.code.sf.net/p/dex2jar/code dex2jar
        cd dex2jar
        # or update exists hg repository from googlecode
        cd dex2jar
        hg pull http://hg.code.sf.net/p/dex2jar/code

  2. switch to branche 2.x 
        
        hg up -r 2.x

  3. build the project 
        
        mvn install

if build successfull, the zip file is under dex-tools/target/. 

# Other code mirrors
  1. Bitbucket <https://bitbucket.org/pxb1988/dex2jar>
  2. Google Code <https://code.google.com/p/dex2jar/> *outdated, my account is banned*
