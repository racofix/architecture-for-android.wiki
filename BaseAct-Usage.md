## BaseAct Usage
在 App 开发中会有很多 Activity 把这些 Activity 的共有方法封装 BaseAct 中，让子类能够共享父类的方法，从而提高代码的可读性、复用性及方便管理。那么Activity 中有哪些共有功能？如：初始化布局、标题、findViewById、Toast、Loading、跳转Activity，我们可以封装一层简化他们的使用。

### talk is cheap, show you the code
[BasicKnife 实现](https://github.com/meikoz/Basic/tree/mvp/logic/core/src/main/java/basic2/control/annotation/BasicKnife.java)
```
/**
 * @USER: https://github.com/meikoz
 * @DATE: 2017/5/17
 */
public abstract class BaseAct<T extends BaseLogicImp> extends FragmentActivity implements BaseV {

    protected abstract void setupLayout();

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        BasicKnife.of(this);
        setupLayout();
    }
}
```

### @LayoutId注解的使用
JakeWharton 大神的[ButterKnife](https://github.com/JakeWharton/butterknife) 基于注解，到把时间放到编译期，生成查找类的代码，不使用放射，确实很不错，性能跟手写findViewById差不多。在 ButterKnife 基础上又增加 @interface LayoutId，这样 setContentView 通过 LayoutId 找到对应的布局。
```
@LayoutId(R.layout.act_login)
public class LoginAct extends BaseAct {

    @Override
    protected void setupLayout() {
    }
}
```


