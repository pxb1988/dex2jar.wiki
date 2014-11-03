1. Download dex2jar from <https://sourceforge.net/projects/dex2jar/files/>
1. Extract dex2jar-version.zip to a folder. for example _/home/panxiaobo/_, _C:\_

~~~~~~
    unzip -x dex2jar-version.zip -d /home/panxiaobo
~~~~~~

1. use dex2jar to generate .jar file. dex2jar will generate a file named _someApk-dex2jar.jar_ in the working folder. 

~~~~~~
    # For Linux, Mac OSX, Cygwin
    sh /home/panxiaobo/dex2jar-version/d2j-dex2jar.sh /home/panxiaobo/someApk.apk
    # For Windows
    C:\dex2jar-version\d2j-dex2jar.bat someApk.apk
~~~~~~

1. use a decompiler to view the source. 
    * [jd-gui](http://jd.benow.ca/)
    * [JAD](http://www.varaneckas.com/jad)
    * [Procyon](https://bitbucket.org/mstrobel/procyon)

1. that's it 
