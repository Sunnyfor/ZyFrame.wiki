## BaseActivity
#### 为Activity提供一些常用的方法
<br/>

### **需要实现的方法：**
<br/>

#### 方法名：
### initLayout
```
abstract fun initLayout(): Any
```

#### 返回值 Any的取值范围：
##### Int  （LayoutRes 正常加载资源布局）
##### View  （ 通过代码创建的View ，例如：ViewBiding.root ）
##### Fragment （单纯的加载一个Fragment到根布局）
###### 注：其他类型忽略处理，显示空白

<br/>
<br/>

#### 方法名：
### initView
```
abstract fun initView()
```
###### 注：初始化View操作

<br/>
<br/>

#### 方法名：
### loadData
```
abstract fun loadData()
```
###### 注：加载数据或网络请求

<br/>
<br/>

#### 方法名：
### onClickEvent
```
abstract fun onClickEvent(view: View)
```
###### 注：注册点击事件的统一回调处理 
###### 例如：
```
 override fun onClickEvent(view: View) {
     when(view.id){
         R.id.view1-> Log.i("tag","1")
         R.id.view2-> Log.i("tag","1")
         R.id.view3-> Log.i("tag","1")
     }
 }
```
###### 注册点击事件可通过：

#### 单独注册(原生API)
```
1.  setOnClickListener(view)
```
#### 批量注册(扩展API)
```
2.  setOnClickListener(view1,view2,view3)
```


<br/>
<br/>

#### 方法名：
### onClose
```
abstract fun onClose()
```
###### 注：用于回收释放资源（页面关闭）
