
```
apply plugin: 'intercepter-plugin' // 插件

AutoIntercepter {
    intercepterList = [
            [
                    "annotation"       : "com.dodge.plugin.TestAnnotation",
                    "intercepterName"  : "com.dodge.plugin.TestIntercepter",
                    "intercepterMethod": "intercept"
            ],
            [
                    "annotation"       : "注解包名",
                    "intercepterName"  : "拦截器包名",
                    "intercepterMethod": "拦截器的对应方法"
            ]
    ]
}

```

一些限制
> 一个方法只支持添加一个拦截器

> 自定义拦截器目前只能用于返回 void 的方法

> 拦截器的拦截方法暂时只支持空的参数的方法







