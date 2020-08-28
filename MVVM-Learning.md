# MVVM Learning



编程是一个创造性的领域



## ViewModel

* ViewModel 是一种用来存储和管理UI相关数据的类。ViewModel保存与屏幕关联的所有数据，并创建getter封装数据。
* 为每个屏幕创建一个ViewModel，将用于显示UI的代码与数据分开。
* 不要让 ViewModel（MVVM架构） 和 Presenter（MVP架构） 接触到 Android 框架中的类，避免在 ViewModel 中持有 View 的引用，降低内存泄漏的风险。因为ViewModel的生命周期超过了UI Controller（例：多次旋转屏幕时创建了多个Activity实例，但只有一个ViewModel实例），所以ViewModel中不应保留对Activity、Fragment、Context及View的引用。



## View

* UI Controller（Activity/Fragment）在发生UI交互时显示、更新数据。
* 数据驱动型界面中，UI Controller在数据发生更改时更新视图，并负责将用户操作通知给ViewModel。



## ViewBinding

* 对模块启用ViewBinding支持（Android Studio 3.6及以上版本）
* 添加LiveData和ViewModel依赖

app/build.gradle

```xml
android {
	viewBinding {
		enabled = true
	}
}
```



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



LiveData是一个可观察的数据持有类（数据存储器），具有感知生命周期的功能，可以在多个 Activity、Fragment 和 Service 之间共享。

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



## DataBinding

借助表达式语言，在布局中编写表达式`"@{}"`进行事件分发。DataBinding会为每个布局文件生成一个绑定类（例：布局文件activity_main.xml生成ActivityMainBinding.java）。

DataBinding布局以`<layout>`作为根标记，内嵌`<data>`元素和`<View>`元素（例：<ConstraintLayout>）



* 对app或module启用databinding支持

```xml
android {
	dataBinding {
		enabled true
	}
}
```

* 准备DataBinding布局

```xml
<layout>
    <data/>
    <ConstraintLayout>
        ...
    </ConstraintLayout>
</layout>
```

* 在View层使用DataBinding

```java
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        ActivityMainBinding binding = DataBindingUtil.setContentView(this, R.layout.activity_main);
    }
}
```



表达式语言支持的运算符和关键字：

- 算术运算符 `+ - / * %`
- 字符串连接运算符 `+`
- 逻辑运算符 `&& ||`
- 二元运算符 `& | ^`
- 一元运算符 `+ - ! ~`
- 移位运算符 `>> >>> <<`
- 比较运算符 `== > < >= <=`（）
- `instanceof`
- 分组运算符 `()`
- 字面量运算符 - 字符、字符串、数字、`null`
- 类型转换
- 方法调用
- 字段访问
- 数组访问 `[]`
- 三元运算符 `?:`

> 注：
>
> 1.在表达式中使用字符串时，需要替换引号（例：android:text='@{index + ""}'）。
>
> 2.`< `需要转义为 `&lt;`。



Null合并运算符`??`：

示例：`a ?? b`

说明：如果a非null，运算结果为a，否则为b。等效于三元运算`a != null ? a : b`。



### 使用DataBinding填充数据

app/build.gradle

```xml
android {
	...
	dataBinding {
		enabled true
	}
}
```



java/{package}/entity/UserInfo.java

```java
public class UserInfo {
    
    private final String username;
    
    public UserInfo(String username) {
        this.username = username;
    }

    public String getUsername() {
        return username;
    }
}
```



res/layout/activity_main.xml

```xml
<layout xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        xmlns:tools="http://schemas.android.com/tools">
    <data>
        <variable
            name="userInfo"
            type="{package}.entity.UserInfo"/>
    </data>
    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent">
        
        <TextView
            android:id="@+id/textView"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintHorizontal_bias="0.5"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent"
            android:text="@{userInfo.username}"/>
    </androidx.constraintlayout.widget.ConstraintLayout>
</layout>
```



java/{package}/view/MainActivity.java

```java
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        ActivityMainBinding binding = DataBindingUtil.setContentView(this, R.layout.activity_main);
        
        UserInfo userInfo = new UserInfo("E-Sun");
        binding.setUserInfo(userInfo);
    }
}
```



### 使用DataBinding实现按钮点击事件

app/build.gradle

```xml
android {
	...
	dataBinding {
		enabled true
	}
}
```



res/layout/activity_main.xml

```xml
<layout xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        xmlns:tools="http://schemas.android.com/tools">
    <data/>
    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent">
        
        <Button
            android:id="@+id/button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Button"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintHorizontal_bias="0.5"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent"/>
    </androidx.constraintlayout.widget.ConstraintLayout>
</layout>
```



java/{package}/view/MainActivity.java

```java
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        ActivityMainBinding binding = DataBindingUtil.setContentView(this, R.layout.activity_main);
        binding.button.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick() {
                System.out.println("用户点击了按钮");
            }
        });
    }
}
```



### 使用ViewModel + DataBinding实现按钮点击事件

java/{package}/viewmodel/MainViewModel.java

```java
public class MainViewModel extends ViewModel {
    
    public void onClickButton() {
        System.out.println("用户点击了按钮");
    }
}
```



res/layout/activity_main.xml

```xml
<layout xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        xmlns:tools="http://schemas.android.com/tools">
    <data>
        <variable
            name="viewmodel"
            type="{package}.viewmodel.MainViewModel"/>
    </data>
    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent">
        
        <Button
            android:id="@+id/button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Button"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintHorizontal_bias="0.5"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent"
            android:onClick="@{() -> viewmodel.onClickButton()}"/>
    </androidx.constraintlayout.widget.ConstraintLayout>
</layout>
```



java/{package}/view/MainActivity.java

```java
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // 获取UI Controller对应的ViewModel实例
        MainViewModel viewModel = new ViewModelProvider.(this).get(MainViewModel.class);
        // 获取layout对应的DataBinding实例
        ActivityMainBinding binding = DataBindingUtil.setContentView(this, R.layout.activity_main);
        /* 
         * 将ViewModel实例分配给DataBinding中的属性
         * setViewmodel()为layout中<variable>标签的name属性值根据驼峰命名法生成的Setter
         */
        binding.setViewmodel(viewModel);
    }
}
```



### 通过双向数据绑定实现输入框内容缓存

java/{package}/entity/UserInfo.java

```java
public class UserInfo {
    
    private final String username;
    
    public UserInfo(String username) {
        this.username = username;
    }

    public String getUsername() {
        return username;
    }
    
    public void setUsername(String username) {
        this.username = username;
    }
    
    @Override
    public String toString() {
        return "UserInfo{" +
                "username='" + username + '\'' +
                '}';
    }
}
```

`注：数据对象需要提供Getter、Setter，用于实现DataBinding的双向数据绑定功能。`



java/{package}/viewmodel/MainViewModel.java

```java
public class MainViewModel extends ViewModel {
    
    private UserInfo userInfo;
    
    public UserInfo getUserInfo() {
        if (userInfo == null) {
            // 启动应用时从缓存中（SharedPreferences、File等）获取数据
            userInfo = new UserInfo("E-Sun");
        }
        return userInfo;
    }
    
    public void onClickButton() {
        // 用户输入时，数据自动更新。点击按钮验证双向数据绑定效果。
        System.out.println("用户点击了按钮，" + userInfo.toString());
    }
}
```



res/layout/activity_main.xml

```xml
<layout xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        xmlns:tools="http://schemas.android.com/tools">
    <data>
        <variable
            name="viewmodel"
            type="{package}.viewmodel.MainViewModel"/>
    </data>
    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent">
        
        <EditText
            android:id="@+id/editText2"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintHorizontal_bias="0.5"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent"
            android:hint="请输入用户名"
            android:inputType="text"
            android:text="@={viewmodel.username}"/>
        
        <Button
            android:id="@+id/button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Button"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintHorizontal_bias="0.5"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/editText"
            android:onClick="@{() -> viewmodel.onClickButton()}"/>
    </androidx.constraintlayout.widget.ConstraintLayout>
</layout>
```

`注：@={}为双向绑定表达式`



java/{package}/view/MainActivity.java

```java
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // 获取UI Controller对应的ViewModel实例
        MainViewModel viewModel = new ViewModelProvider.(this).get(MainViewModel.class);
        // 获取layout对应的DataBinding实例
        ActivityMainBinding binding = DataBindingUtil.setContentView(this, R.layout.activity_main);
        /* 
         * 将ViewModel实例分配给DataBinding中的属性
         * setViewmodel()为layout中<variable>标签的name属性值根据驼峰命名法生成的Setter
         */
        binding.setViewmodel(viewModel);
    }
}
```



## LiveData

### 使用LiveData

* 在ViewModel中创建LiveData实例。

* 在UI Controller中创建Observer对象，并在Observer对象的onChanged()中实现UI刷新逻辑。LiveData对象中的值更新时，会回调处于活跃状态的LifecycleOwner中已注册的Observer对象的onChanged()方法。
* 在UI Controller的onCreate()中，通过ViewModel获取LiveData实例，并调用LiveData实例的observe()方法（需指定LifecycleOwner对象，通常为当前UI Controller）注册Observer对象。



### LiveData + ViewModel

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
```

```java
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_main);
        
        // 获取ViewModel实例
        MainViewModel viewModel = new ViewModelProvider.(this).get(MainViewModel.class);
        
        // 创建Observer对象，用于接收数据更新通知，执行UI刷新逻辑
        Observer<Object> observer = new Observer<Object>() {
            @Override
            public void onChanged(Object obj) {
                // TODO: 刷新UI
            }
        };
        
        // 获取LiveData实例，注册Observer对象
        viewModel.getData().observe(this, observer);
    }
}
```

```java
public class MainFragment extends Fragment {
    
    public static MainFragment newInstance() {
        return new MainFragment();
    }

    @Override
    public View onCreateView(@NonNull LayoutInflater inflater, @Nullable ViewGroup container,
                             @Nullable Bundle savedInstanceState) {
        return inflater.inflate(R.layout.fragment_main, container, false);
    }
    
    @Override
    public void onActivityCreated(@Nullable Bundle savedInstanceState) {
        super.onActivityCreated(savedInstanceState);
        
        // 获取ViewModel实例
        MainViewModel viewModel = new ViewModelProvider(this).get(PatientsViewModel.class);
        // 创建Observer对象，用于接收数据更新通知，执行UI刷新逻辑
        Observer<Object> observer = new Observer<Object>() {
            @Override
            public void onChanged(Object obj) {
                // TODO: 刷新UI
            }
        };
        
        // 获取LiveData实例，注册Observer对象
        viewModel.getData().observe(getViewLifecycleOwner(), observer);
    }
}
```



### LiveData + DataBinding

```java
public class MainActivity extends AppCompatActivity {
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // 获取layout对应的DataBinding
        ActivityMainBinding binding = DataBindingUtil.setContentView(this, R.layout.activity_main);
        // 将当前UI Controller指定为生命周期所有者
        // 数据改变，UI自动
        binding.setLifecycleOwner(this);
    }
}
```



## Repository

Repository，存储区模块，可以视为不同数据源（持久性模型、网络服务和缓存）之间的媒介。

建议存储区将某个数据源指定为应用其余部分的单一可信来源。



## 服务定位器

服务定位器模式提供了一个注册表，类可以从中获取其依赖项而不构造它们。



## Room

### 创建数据库类

```java
public abstract 
```



* 向POJO 添加类注解`@Entity`，向该类的`id`字段添加`@PrimaryKey`注解，将POJO 对象映射到数据库的表中，并将`id`标记为该表的主键。



## 应用框架

MVVM + ViewBinding + LiveData + Retrofit + RxJava + Repository(Room)



