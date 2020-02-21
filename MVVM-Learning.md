# MVVM Learning

ViewModel 是一种用来存储和管理UI相关数据的类。

为每个屏幕创建一个ViewModel，将用于显示UI的代码与数据分开。

ViewModel保存与屏幕关联的所有数据，并创建getter封装数据。

不要让 ViewModel（MVVM架构） 和 Presenter（MVP架构） 接触到 Android 框架中的类，避免在 ViewModel 中持有 View 的引用，降低内存泄漏的风险。

UI Controller（Activity/Fragment）在发生UI交互时显示、更新数据。

因为ViewModel的生命周期超过了UI Controller（例：多次旋转屏幕时创建了多个Activity实例，但只有一个ViewModel实例），所以ViewModel中不应保留对Activity、Fragment、Context及View的引用。



* 添加LiveData和ViewModel依赖

app/build.gradle

```xml
dependencies {
	...
	implementation 'androidx.lifecycle:lifecycle-extensions:2.2.0'
}
```

* 继承ViewModel

```java
public class MainViewModel extends ViewModel {
    
    private MutableLiveData<Object> data;
    
    public LiveData<Object> getData() {
        if (data == null) {
            data = new MutableLiveData<>();
            // TODO: 初始化数据操作（异步）
        }
        return data;
    }
}

public class MainViewModel extends AndroidViewModel {
    // 需要使用Application获取系统服务或全局变量时
}
```

* 在UI Controller的onCreate()中关联UI Controller、ViewModel

```java
public class MainActivity extends Activity {
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
   		setContentView(R.layout.activity_main);
        ViewModel viewModel = ViewModelProviders.of(this).get(MainViewModel.class);
    }   
}
```

* 在UI Controller中使用ViewModel

```java
public class MainActivity extends Activity {
    
    private ViewModel mViewModel;
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
   		setContentView(R.layout.activity_main);
        mViewModel = ViewModelProviders.of(this).get(MainViewModel.class);
        mViewModel.getData().observe(this, new Observer<Object>() {
            @Override
            public void onChanged(@Nullable Object obj) {
                // TODO: 更新UI显示内容
            }
        });
    }
    
    public void onViewEvent(View v) {
        // 用户进行UI交互
        // TODO: 更新数据
    }
}
```



UICtroller（Activity/Fragment）首次调用ViewModelProviders.of()时，程序将创建一个新的ViewModel实例。再次调用时（例：恢复Activity时再次执行onCreate()），程序将返回预先存在的ViewModel，达到保存数据的功能。



LifycycleOwner的实例包含AppCompatActivity、Fragment。



LiveData是一个可观察的数据持有类，具有感知生命周期的功能，可以在多个 Activity、Fragment 和 Service 之间共享。

LiveData仅在数据发生更改时才发送更新，并且仅发送给活跃观察者。此行为的一种例外情况是，观察者从非活跃状态更改为活跃状态时也会收到更新。此外，如果观察者第二次从非活跃状态更改为活跃状态，则只有在自上次变为活跃状态以来值发生了更改时，它才会收到更新。



LiveData解决了android开发者需要去手动处理生命周期的痛点。



ViewModel只能向观察者公开不可变的LiveData对象（例：MutableLiveData），需要通过MutableLiveData公开的setValue(T)和postValue(T)更新数据。



observe() 方法将传递 Fragment（它是 LifecycleOwner 的实例）作为第一个参数。这样做表示此观察者已绑定到与所有者关联的 Lifecycle 对象，这意味着：

* 如果 Lifecycle 对象未处于活跃状态，那么即使值发生更改，也不会调用观察者。
* 销毁 Lifecycle 对象后，会自动移除观察者。



使用包装类或者另一个 LiveData 来暴露数据的状态信息

使用LiveData

* 在应用组件的onCreate()中开始观察LiveData对象

* 更新LiveData对象

```java
// 在主线程中更新LiveData对象
viewModel.getData().setValue(obj);

// 在work线程中更新LiveData对象
viewModel.getData().postValue(obj);
```

* 转换LiveData

```java
// Interger转String
MutableLiveData<Integer> liveData = new MutableLiveData<>();
Transformations.map(liveData, new Function<Integer, String>() {
    @Override
    public String apply(Integer i) {
        // TODO: 转换数据
        return String.valueOf(i);
    }
}).observe(this, new Observer<String>() {
   	@Override
    public void onChanged(@Nullable String str) {
        // str为转换后的数据
    }
});
```



为了有效的保存和恢复 UI 状态，使用 onSaveInstanceState() 和 ViewModel 组合。



ViewBinding

