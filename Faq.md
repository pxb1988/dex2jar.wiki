# FAQ

  1. Is dex2jar a dex decompiler
  1. How to decompile a dex file
  1. Got OutOfMemoryError: Java heap space
  1. Want to modify a apk/dex file
  1. Want to read dex file using dex2jar
  1. Build dex2jar from source
  1. java.lang.UnsupportedClassVersionError: Bad version n
  1. How can I get the nightly build of dex2jar
  1. How to convert jar bak to dex

### Is dex2jar a dex decompiler

No, dex2jar is a tool for converting Android's .dex format to Java's .class format. just one binary format to another binary format, not to source. 

### How to decompile a dex file

See the [User Guide](UserGuide)

### Got OutOfMemoryError: Java heap space

In version 0.0.7.8 and before, dex2jar use the default memory size of JVM. To translate A dex file that contains very large instruction size will cause the Error. try to add **-Xms512m -Xmx1024m** to dex2jar.bat or dex2jar.sh 

    java -Xms512m -Xmx1024m -cp "%CLASSPATH%" pxb.android.dex2jar.v3.Main %*

### Want to modify a apk/dex file

the d2j-smali/d2j-baksmali have the same function with [smali/baksmali](http://code.google.com/p/smali/).

    # disassemble the dex to smali files
    d2j-baksmali.sh abc.apk
    # assemble smali files to dex
    d2j-smali.sh out -o classes.dex


dex2jar also support modify a dex/apk file after it convert to .class file. Here is an Example [how to modify a apk file with dex-tools](ModifyApkWithDexTool). 

alternatives:[smali/baksmali](http://code.google.com/p/smali/),[asmdex](http://asm.ow2.org/asmdex-index.html),[dexmaker](http://code.google.com/p/dexmaker/), they are excellent tools work with dex/odex directly, you should give it a try. 

### Want to read dex file using dex2jar

    DexFileReader r = new DexFileReader(...);
    DexFileNode n = new DexFileNode();
    DexFileWriter w = new DexFileWriter();
    // reade dex to DexFileNode
    r.accept(n);
    ... // modify DexFileNode here
    // copy modified DexFileNode to DexWiter
    n.accept(w);
    byte[] data = w.toByteArray();
    ... // save data


### Build dex2jar from source

See the [How to buid dex2jar from source](BuildFromSource)

### Got Bad version n UnsupportedClassVersionError: Bad version n

Please check the version of jdk:

   1. dex2jar-0.0.9.x require jdk6+
   1. dex2jar-2.x require jdk7+

### How can I get the nightly build of dex2jar

dex2jar host an CI server on [cloudbees](http://www.cloudbees.com), you can get the nightly here: <https://dex2jar.ci.cloudbees.com/job/dex2jar-2.x/lastStableBuild/com.googlecode.dex2jar$dex-tools/>


### How to convert jar to dex

the dx tool from [android sdk](https://developer.android.com/sdk/index.html) can do the job

    dx --dex --output=classes.dex abc.jar

and the [d2j-jar2dex] from dex2jar also can do the job

    d2j-jar2dex.sh --output=classes.dex abc.jar

