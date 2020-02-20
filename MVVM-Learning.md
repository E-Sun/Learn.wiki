# MVVM Learning



为每个屏幕创建一个ViewModel，将用于显示UI的代码与数据分开。

ViewModel保存与屏幕关联的所有数据，并创建getter、setter封装数据。

UI Controller（Activity/Fragment）在发生UI交互时显示、更新数据。

因为ViewModel的生命周期超过了UI Controller（例：多次旋转屏幕时创建了多个Activity实例，但只有一个ViewModel），所以ViewModel中不应保留对Activity、Fragment、Context及View的引用。



* 继承ViewModel

```java
public class MainViewModel extends ViewModel {
    
    private MutableLiveData<Object> data;
    
    public MutableLiveData<Object> getData() {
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
        displayData(mViewModel.getData());
    }
    
    public void onViewEvent(View v) {
        // 用户进行UI交互
        // TODO: 更新数据
        displayData(mViewModel.getData());
    }
    
    private void displayData(MutableLiveData<Object> data) {
        data.observe(this, new Observer<Object>() {
            @Override
            public void onChanged(@Nullable final Object data) {
                // TODO: 更新UI显示内容
            }
        });
    }
}
```



UICtroller（Activity/Fragment）首次调用ViewModelProviders.of()时，程序将创建一个新的ViewModel实例。再次调用时（例：恢复Activity时再次执行onCreate()），程序将返回预先存在的ViewModel，达到保存数据的功能。



LiveData 仅在数据发生更改时才发送更新，并且仅发送给活跃观察者。此行为的一种例外情况是，观察者从非活跃状态更改为活跃状态时也会收到更新。此外，如果观察者第二次从非活跃状态更改为活跃状态，则只有在自上次变为活跃状态以来值发生了更改时，它才会收到更新。



* 更新LiveData对象

```java
viewModel.getData().setValue(obj);
```





