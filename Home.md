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

![mvp概览](https://github.com/limedroid/XDroidMvp/blob/master/mvp.png)

简而言之：P充当V和M的中间人，当V中需要M时，才会有P.

> XActivity、XFragment、XLazyFragment是对V的封装，
> XPresent是对P的封装。
> 可直接继承这些类，简化操作.

### 简单UI可以没有P

> 适合V中不需要M的情况，如网络api操作、数据缓存等.

此时`getP()`会返回null，换而言之，在v中不需要调用`getP()`方法

```java
public class NoPActivity extends XActivity{

    @Override
    public Object newP() {
        return null;
    }
}
```

### 一个P对应一个V

> 适合绝大多数情况

此时在P中可通过`getV()`获取对应的V，
在V中可通过`getP()`获取对应的P

V的定义:

```java
public class SinglePActivity extends XActivity<PSingle>{

    @Override
    public PSingle newP() {
        return new PSingle();
    }
}
```

P的定义：

```java
public class PSingle extends XPresent<SinglePActivity>{

}
```

### 一个P对应多个V

> 此种情况也时常出现，和上面一样，
> 在P中可通过`getV()`获取对应的V，
> 在V中可通过`getP()`获取对应的P

#### step1 定义V的接口

```java
public interface ICommonV extends IView<PMulti>{
    void showError(Exception e);		//这是示例方法
}
```

#### step2 定义V

BActivity的定义:

```java
public class BActivity extends XActivity<PMulti> implements ICommonV {
    @Override
    public void initData(Bundle savedInstanceState) {
        getP().loadData();
    }

    @Override
    public int getLayoutId() {
        return 0;
    }

    @Override
    public PMulti newP() {
        return new PMulti();
    }


    @Override
    public void showError(Exception e) {

    }
}
```

CActivity的定义:

```java
public class CActivity extends XActivity<PMulti> implements ICommonV{


    @Override
    public void initData(Bundle savedInstanceState) {
        getP().loadData();
    }

    @Override
    public int getLayoutId() {
        return 0;
    }

    @Override
    public PMulti newP() {
        return new PMulti();
    }

    @Override
    public void showError(Exception e) {

    }
}
```

#### step3 定义P

```java
public class PMulti extends XPresent<ICommonV>{

	//这是示例方法
    public void loadData(){
        getV().showError(new IllegalStateException(""));
    }
}
```

### `RxPermissions`的使用

> 在V中调用`getRxPermissions()`即可获取到`RxPermissions`实例。

```java
getRxPermissions()
                .request(Manifest.permission.CAMERA)
                .subscribe(new Action1<Boolean>() {
                    @Override
                    public void call(Boolean granted) {
                        if (granted){
                            //TODO 许可
                            
                        }else{
                            //TODO 未许可
                            
                        }
                    }
                });
```
 
### VDelegate的使用
`VDelegate`中放置一些常用的方法，如显示加载中对话框。。。

```java
getvDelegate().toastShort("");
getvDelegate().gone(true,null);
getvDelegate().toastLong("");
...
```

<a name="2"></a>
## Base篇

<a name="3"></a>
## ImageLoader篇

<a name="4"></a>
## Net篇

<a name="5"></a>
## Router篇

<a name="6"></a>
## RxBus篇

<a name="7"></a>
## Cache篇

<a name="8"></a>
## Kit篇

<a name="9"></a>
## Log篇

<a name="10"></a>
## XDroidConf篇






