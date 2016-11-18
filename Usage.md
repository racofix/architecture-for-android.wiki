![576d518130720.png](http://upload-images.jianshu.io/upload_images/893513-1def4a8f5cf23400.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
## 搭建一个新的Android项目，你会怎么做？
```
每个人对应用框架的理解不相同，但是最终达到的效果应该是一样：
①降低项目的复杂性
②易扩展、易修改、可重用性强、可维护性强
③职责单一，功能清晰
```
在android开发项目中，我们首先要考虑每个项目的共同点，比如说：Mvp、网络请求层、Base存放View的基类、Log日志、App crash、刷新加载更多、Loading、广告图、支持ListView,RecyclerView的BaseAdater、通知栏沉浸式、图片加载缓存、底部导航功能．．．
那么这些功能是每个项目都必须需要的功能，那么可不可以以把这些通用的东西抽取呢？从自己的一些实践经验来总结这部分通用的东西作为一份善意的分享。

## 项目工程搭建
[App工程结构搭建：几种常见Android代码架构分析](http://blog.csdn.net/hpb21/article/details/45399569)

![App工程包结构.png](http://upload-images.jianshu.io/upload_images/893513-24d5f6406fc91d8f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

包名的作用一目了然，在别人接手这个项目的时候就会相对简单
- adapter 适配器，如果业务复杂，根据不同的业务可以添加子包来进行分类
- api 网络请求层的封装 retrofit &okhttp3 &rxjava
- base 用来存放View的基类，例如BaseAcitivity、BaseFragment、BaseSwipeBackActivity、BasePresent
- manage 用来存放一些通用的管理类: Crash、ImageLoader、Logger
- model 封装Mvp Logic池，通过注解的方式contact和presenter进行实例化和bindView，使用时直接使用mPresenter
- ui 自定义View 滑动删除，底部导航

## common libraries 开源库的选型
- android-architecture: [谷歌Mvp示例code-Android Architecture MVP + Dagger2](https://github.com/googlesamples/android-architecture)
- retrofit: [retrofit Square出品的网络请求库，极大的减少了http请求的代码和步骤.](https://github.com/square/retrofit)
- okhttp: [据说Android4.4的源码中可以看到HttpURLConnection已经替换成OkHttp实现了](https://github.com/square/okhttp)
- rxjava: [rxjava提供优雅的响应式Api解决异步请求.](https://github.com/ReactiveX/RxJava)
- ButterKnife: [ButterKnife解放控件对象实例化,从此告别findviewbyId](http://www.cnblogs.com/flyme/p/4517560.html)
- gilde: [Google推荐:Glide功能强大图片加载缓存库](https://github.com/bumptech/glide)
- LeakCanary: [LeakCanarySquare出品的专门用来检测Android和Java的内存泄漏](https://github.com/square/leakcanary)
```
//squareup
compile 'com.squareup.retrofit2:retrofit:2.1.0'
compile 'com.squareup.retrofit2:converter-gson:2.1.0'
compile 'com.squareup.retrofit2:adapter-rxjava:2.1.0'
compile 'com.squareup.okhttp3:logging-interceptor:3.4.1'
compile 'com.jakewharton:butterknife:7.0.1'
compile 'com.github.bumptech.glide:glide:3.7.0'
compile 'io.reactivex:rxjava:1.1.5'
compile 'io.reactivex:rxandroid:1.2.0'
compile 'com.jcodecraeer:xrecyclerview:1.2.7'
```

## Usage Gradle
#### build.gradle导入Basic框架
```
dependencies {
    compile 'com.meikoz.basic:core:1.0.2'
}
```
#### Application init Logger，Note:Use LogLevel.NONE for the release versions.
```
Logger
  .init(getPackageName())         // default PRETTYLOGGER or use just init()
  .methodCount(3)                 // default 2
  .hideThreadInfo()               // default shown
  .logLevel(BuildConfig.DEBUG ? LogLevel.FULL : LogLevel.NONE)  // default LogLevel.FULL
```
#### Your interface Presenter and  PresenterImpl class for mvp
```
@Implement(MainLogicImpl.class)
public interface MainLogicI {
    void onLoadData2Remote();

    interface MainView extends BaseView {
        void onLoadSuccessHandler(String responce);
    }
}

public class MainLogicImpl extends BasePresenter<MainLogicI.MainView>
    implements MainLogicI {
    @Override
    public void onLoadData2Remote() {
        getView().onLoadSuccessHandler("请求成功,返回数据");
    }
}
```
#### mvp使用方法,不需要每次都初始化Presenter和bindView
如果你的Activity需要Present重写super.onInitData2Remote();然后BaseActivity调用getLogicImpl()返回Presenter实例并且bindView，如果Presenter池子中含有当前Presenter直接取出，如果没有实例就add到Presenter池子中.
那么你在Activity/Fragment中就可以直接使用（MainLogicImpl）mPresent，直接强转成你要使用的presenter实例
```
   @Override
    protected Class getLogicClazz() {
        return your interface MainLogicI class;//return MainLogic.class是Presenter要实现的接口
    }

    @Override
    protected void onInitData2Remote() {
        super.onInitData2Remote();
    }

activity implements MainLogicI.MainView
 @Override
 public void onLoadSuccessHandler(String responce) {
   //返回的数据结果
 }
```
## 更多示例代码请查看https://github.com/meikoz/Basic/wiki/Usage
```
感谢所有为Open Sourece做无私贡献Developer和Organizations,使我们学习到更多的知识
```