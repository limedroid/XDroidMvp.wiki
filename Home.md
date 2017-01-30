# XDroidMvp的最佳打开姿势

## 概述

**XDroidMvp**也许是目前最好的mvp框架，至少是使用难度最低、维护成本最小的mvp框架。

![XdroidMvp概览](https://github.com/limedroid/XDroidMvp/blob/master/art/XdroidMvp_total.png)

## Get Started

使用，仅需四步：

### step1  

clone 'XDroid'库到本地:
```groovy
git clone https://github.com/limedroid/XDroidMvp.git
```

### step2

将`mvp`作为依赖库，在您的app module 中 添加如下依赖:
```groovy
compile project(':mvp')
```

### step3

拷贝`conf.gradle`到您的项目根目录，并修改项目gradle文件下引入：
```groovy
apply from: "conf.gradle"
```

并添加:

```groovy
allprojects {
    repositories {
        jcenter()
        maven { url "https://jitpack.io" }
    }
}
```

### step4

修改`XDroidConf`配置类，主要针对log、cache、router、imageloader。若采用默认配置，此步骤可略过.

<a name="1"></a>
## Mvp篇

<a name="2"></a>
## Base篇

<a name="3"></a>
## ImageLoader篇

<a name="4"></a>
## Net篇

<a name="5"></a>
## Router篇

<a name="6"></a>
## rxBus篇

<a name="7"></a>
## Cache篇

<a name="8"></a>
## Kit篇

<a name="9"></a>
## Log篇

<a name="10"></a>
## XDroidConf篇






