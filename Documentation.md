# Introduction

GBoot makes it easy to create stand-alone, production-grade application that you can "just run".
GBoot doesn't have any depency out of box, you can used with it whatever technology or library you want (E.g.: guice, spring, jersey 2, etc.)
GBoot for the moment is focused to use Guice as default DI engine, because for spring already exists spring-boot and the purpos of this project it is to offer an alternative to spring-boot.

# Features

* Create stand-alone applications
* Embed Tomcat, Jetty or Undertow directly (no need to deploy WAR files)
* Absolutely no code generation and no requirement for XML configuration
* GBoot is comming also with some small starters for guice and jersey 2 deployed on jetty, tomcat or undertow

# Quick start
Gradle file for usage with guice, embedded jetty and jersey 2:
<pre>
<code>
buildscript {
    repositories {
        jcenter()
    }

    dependencies {
        classpath group: 'com.github.atdi.gboot', name: 'gboot-plugin', version: '0.1.2'
    }
}
apply plugin: 'java'
apply plugin: 'com.github.atdi.gboot'

gBoot {
    startClass = "Specify your main class"
}

dependencies {
    // Guice dependencies
    compile("com.google.inject:guice:4.0-beta5")
    // Jersey dependencies
    compile("org.glassfish.jersey.core:jersey-server:2.17")
    compile("org.glassfish.hk2:guice-bridge:2.3.0")
    compile("org.glassfish.jersey.containers:jersey-container-servlet:2.17")
    compile("org.glassfish.jersey.media:jersey-media-json-jackson:2.17")
    // Embedded jetty dependencies
    compile("org.eclipse.jetty:jetty-server:9.2.10.v20150310")
    compile("org.eclipse.jetty:jetty-servlet:9.2.10.v20150310")
    // Class loader dependency
    loader group: 'com.github.atdi.gboot', name: 'gboot-loader', version: '0.1.2'
    testCompile group: 'junit', name: 'junit', version: '4.11'
}
</code>
</pre>

Now all you need is to build your gradle file which will generate a fat-jar with all the dependent jars inside.
To lunch the app is enough to execute the next java command:
<pre><code>
java -jar $path to your jar
</code></pre>

If you want to start your app using gradle just execute gBootRun task:
<pre><code>
gradle gBootRun
</code></pre>

As you can see you don't have any additional dependency, and you can even use your class loader if you wish.
For a full working exmaples with please have a look to examples: https://github.com/atdi/gboot/tree/master/examples 