# Introduction #

This module help to use JNI libraries simple. Basicaly using of JNI libraries has requirement — you must have all libraries accessable from paths defined in java.library.path system property of JVM. This java.library.path property cannot be changed from Java program. The only one possible way to load your native library from any location — is to use special classloader, who know where is your library is located.

The jniClassLoader module is trinket component with already implemented such classloader. It have one useful feature and some cosmetic features.

# Features #

  * Loading libraries from anywhere
  * Loading libraries from [bundles](JniClassLoaderBundle).
  * Easy loading libraries with [JNI annotations](JniClassLoaderAnnotations)

# Tutorials #
  * [Three steps to start using jniClassLoader](JniClassLoaderStepByStep)

# Real usages #
  * [Windows Context Menu](http://plugins.intellij.net/plugin/?id=1348) plugin for [IntelliJ IDEA](http://www.jetbrains.com/idea/)
