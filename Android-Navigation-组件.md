# Android Navigation Component



## 官网链接

https://developer.android.google.cn/guide/navigation?hl=zh-cn



## 导航概念

* 导航发生在应用中的各个目的地之间，目的地之间通过操作连接。



## 导航原则

* 不应该将条件屏幕（设置页、登录页）是为起始目的地，因为用户只有在特定情况下才会看到这些屏幕。
* 向上按钮显示在屏幕顶部应用栏中，返回按钮显示在屏幕底部系统导航栏中，在应用的任务中向上按钮和返回按钮的行为相同。向上按钮最终只会回到起始目的地，起始目的地不显示向上按钮。在起始目的地按下返回按钮，可以退出应用。
* 在其他应用的任务上使用深层链接启动目的应用时，向上按钮会通过模拟的返回堆栈使用户返回到目的应用的任务，而不是返回到触发深层链接的应用。不过，按下返回按钮会返回到其他应用。



## Android Navigation Component

* 用于具有一个主Activity 和多个 Fragment 目的地的应用。
* 主Activity 与导航图关联，包含一个NavHostFragment。
* 具有多个Activity 目的地的应用，每个Activity 都拥有自己的导航图。



## 导航组件组成

### 导航图（navigation）

* 一种资源文件，包含所有目的地和操作，使用`<navigation>`标签表示导航图。
* 目的地（Direction）：应用中的不同内容区域。
* 操作（Action）：目的地之间的逻辑连接，使用`<action>`标签表示操作。`全局操作`可以从应用中的任意位置转到特定的目的地。



### 导航宿主（NavHost）

* 一个空容器，导航时，目的地会在该容器中交换进出。
* 导航宿主必须派生于`NavHost`，Navigation 组件的默认`NavHost`实现为NavHostFragment。
* 一个Activity 中只能有一个默认导航宿主。



### NavController



## 使用导航组件

### 环境配置

* Android Studio 3.3+
* app/build.gradle

```
dependencies {
    def nav_version = "2.3.0-alpha06"

    // Java language implementation
    implementation "androidx.navigation:navigation-fragment:$nav_version"
    implementation "androidx.navigation:navigation-ui:$nav_version"

    // Kotlin
    implementation "androidx.navigation:navigation-fragment-ktx:$nav_version"
    implementation "androidx.navigation:navigation-ui-ktx:$nav_version"

    // Dynamic Feature Module Support
    implementation "androidx.navigation:navigation-dynamic-features-fragment:$nav_version"

    // Testing Navigation
    androidTestImplementation "androidx.navigation:navigation-testing:$nav_version"
}
```



### 添加、编辑导航图

* 在`Project`窗口中，右击`res`目录 > New > Android Resource File，在File name 输入导航图名称（例：navigation_main），`Resource type` 下拉列表选择Navigation，点击OK，Android Studio 会在res目录下新建navigation资源目录，目录中包含导航图资源文件（例：navigation_main.xml）。
* 添加图标后，打开导航图（例：navigation_main.xml），在`Navigation Editor`中编辑导航图。



### 添加导航宿主

* `android:name`属性包含`NavHost`实现类名称。
* `app:navGraph`属性将`NavHostFragment`与导航图关联。
* `app:defaultNavHost="true"`属性指定当前`Fragment`为默认导航宿主，拦截系统返回按钮操作。



#### 通过XML 编码添加NavHostFragment

layout_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
        xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:tools="http://schemas.android.com/tools"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        tools:context=".MainActivity">

    <fragment
        android:id="@+id/nav_host_fragment"
        android:name="androidx.navigation.fragment.NavHostFragment"
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:defaultNavHost="true"
        app:navGraph="@navigation/navigation_main" />

</androidx.constraintlayout.widget.ConstraintLayout>
```



#### 通过Layout Editor 添加NavHostFragment

* 打开Activity 的布局文件，切换到`Design`模式。
* 在`Palette`面板中，选择Containers > NavHostFragment，拖拽到布局中。
* 选择与当前导航宿主关联的导航图，点击`OK`。



### 添加目的地

* `<navigation>`标签的`app:startDestination`属性将指定`id`所对应的Fragment 作为起始目的地。



HomeFragment.java

```java
public class HomeFragment extends Fragment {
    
    public View onCreateView(@NonNull LayoutInflater inflater,
                             ViewGroup container, Bundle savedInstanceState) {
        return inflater.inflate(R.layout.fragment_home, container, false);
    }
}
```



navigation_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<navigation xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/navigation_main"
    app:startDestination="@id/homeFragment">

    <fragment
        android:id="@+id/homeFragment"
        android:name=".HomeFragment"
        android:label="Home"
        tools:layout="@layout/fragment_home" />

    <fragment android:id="@+id/placeholder" />
</navigation>
```



### 连接目的地

* 操作至少应包含ID和目的地ID。
* `<action>`标签的`android:id`属性声明操作的源和目的地。
* `<action>`标签的`app:destination`属性指定目的地。



navigation_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<navigation xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/navigation_main"
    app:startDestination="@id/homeFragment">

    <fragment
        android:id="@+id/homeFragment"
        android:name=".HomeFragment"
        android:label="Home"
        tools:layout="@layout/fragment_home" />

    <fragment
        android:id="@+id/srcFragment"
        android:name=".SrcFragment"
        android:label="Src"
        tools:layout="@layout/fragment_src" >
        <action 
            android:id="@+id/action_srcFragment_to_dstFragment" 
            app:destination="@id/dstFragment" />
    </fragment>
    
    <fragment
        android:id="@+id/dstFragment"
        android:name=".DstFragment"
        android:label="Dst"
        tools:layout="@layout/fragment_dst" />
</navigation>
```



### 导航到目的地

