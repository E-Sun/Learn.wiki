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



## 导航组件

导航图、导航宿主、NavController



### 导航图（navigation）

* 一种资源文件，包含所有目的地和操作，使用`<navigation>`标签表示导航图。
* 应用的顶级导航图从启动页的初始目的地开始。



#### 目的地（Direction）

应用中的不同内容区域。



#### 操作（Action）

* 目的地之间的逻辑连接，使用`<action>`标签表示操作。
* 通过操作，可以在目的地之间添加动画过渡效果。
* `全局操作`可以从应用中的任意位置转到特定的目的地。
* `app:pupUpTo`属性指定Navigation 库在导航时从返回堆栈中移除指定ID 目的地（第一个进栈）之上的所有目的地，如果返回堆栈中没有指定ID 的目的地，则只添加指定ID 的目的地进栈。
  * A > B > C，`popUpTo`A，此时返回堆栈中有2个A。
  * A > B，`popUpTo`C，此时返回堆栈中有A、B、C。
* `app:popUpToInclusive="true"`属性配合`app:pupUpTo`属性一起使用，表示移除指定ID 目的地之上的所有目的地时，同时移除指定ID 的目的地，保证导航完成时返回堆栈中只有一个指定ID 的目的地。
  * A > B > C，`popUpTo`A，此时返回堆栈中只有新的A。
  * A > B，`popUpTo`C，此时返回堆栈中有A、B、C。



#### 嵌套导航图

* 用于向导、登录流程或其他子流程，实现首次用户体验（FTUE，用户只会在首次启动应用时才会看到的特定流程）。
* 嵌套图表不许具有起始目的地标识。
* 嵌套图表可以复用。
* 嵌套图表之外的目的地无法直接访问嵌套图标内的任何目的地，只能访问嵌套图表。
* 使用URI 进行导航，可以导航到所有导航图的任何目的地。



### 导航宿主（NavHost）

* 一个空容器，导航时，目的地会在该容器中交换进出。
* 导航宿主必须派生于`NavHost`，Navigation 组件的默认`NavHost`实现为NavHostFragment。
* 一个Activity 中只能有一个默认导航宿主。



### NavController

* 处理导航行为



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
* 添加图表后，打开导航图（例：navigation_main.xml），在`Navigation Editor`中编辑导航图。



### 将目的地归入嵌套图表（可选）

* 按住`Shift`键，点击要添加到嵌套图表中的目的地。
* 右键 > Move To Nested Graph > New Graph



### 添加导航宿主

* `android:name`属性包含`NavHost`实现类名称。
* `app:navGraph`属性将`NavHostFragment`与导航图关联。
* `app:defaultNavHost="true"`属性指定当前`Fragment`为默认导航宿主，拦截系统返回按钮操作，需要重写Activity 的`onSupportNavigateUp()`方法。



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



#### 创建操作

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



#### 创建全局操作

* 右击目的地 > Add Action > Global
* 切换到`Text` 模式，根据需求编辑操作相关参数、动画效果

navigation_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<navigation xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/navigation_main"
    app:startDestination="@id/homeFragment">

    ...
    <action 
        android:id="@+id/action_global_dstFragment" 
        app:destination="@id/dstFragment" />
</navigation>
```



### 导航到目的地

* 检索`NavController`。
* 通过Safe Args 生成操作的类。
* 调用`NavController`的`navigate()`某个重载，导航到目的地。
  * `NavController.navigate(NavDirections)`
  * `NavController.navigate(R.id.action_id)`



#### 检索NavController

Java

```java
// 通过当前Fragment 检索NavController
NavHostFragment.findNavController(Fragment);
// 通过NavHostFragment 的id 检索NavController
Navigation.findNavController(Activity, @IdRes int viewId);
// 通过NavHostFragment 对象检索NavController
Navigation.findNavController(View);
```



Kotlin

```kotlin
// 通过当前Fragment 检索NavController
Fragment.findNavController()
// 通过NavHostFragment 的id 检索NavController
Activity.findNavController(viewId: Int)
// 通过NavHostFragment 对象检索NavController
View.findNavController()
```



#### 通过Safe Args 生成操作类

* 源目的地`SrcFragment`，接收目的地`DstFragment`。
* 源目的地操作类`SrcFragmentDirections`，操作方法`actionSrcFragmentToDstFragment()`，可接收定义的参数，返回`NavDirections`对象。



#### 导航到目的地

```java
NavDirections action = SrcFragmentDirections.actionSrcFragmentToDstFragment();
// View 可以是触发导航操作的View 或NavHostFragment
Navigation.findNavController(View).navigate(action);
```



#### 通过全局操作导航到目的地

```java
Navigation.findNavController(View).navigate(R.id.action_global_dstFragment);
```



#### 基于按钮操作导航到目的地

```java
button.setOnClickListener(Navigation.createNavigateOnClickListener(R.id.dstFragment, null));
```



#### 使用URI 导航到隐式深层链接目的地

* 使用URI 进行导航时，返回堆栈不会重置。

```java
Uri deeplink = Uri.parse("android-app://androidx.navigation.app/profile");
Navigation.findNavController(View).navigate(deeplink);
```



### 导航到嵌套图表

navigation_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<navigation>
    <fragment
        ... >
        <action 
            android:id="@+id/action_**fragment_to_navigation_nested"
            app:destination="@id/navigation_nested" />
    </fragment>
    <navigation 
        android:id="@+id/navigation_nested" 
        app:startDestination="..." >
        ...
    </navigation>
</navigation>
```



**Fragment.java

```java
// 传递根图连接到嵌套图表的操作的资源ID 作为操作参数
Navigation.findNavController(View).navigate(R.id.action_**fragment_to_navigation_nested);
```



### 接管向上键（左上角）点击事件

MainActivity.java

```java
public class MainActivity extends AppCompatActivity {
    
    ...
    
    @Override
    protected boolean onSupportNavigationUp() {
        return Navigation.findNavController(this, R.id.nav_host_fragment).navigateUp();
    }
}
```



### 返回到目的地（点击向上键）

* `Navcontroller.navigateUp()`无参重载，默认返回到上一个目的地。
* `NavController.navigateUp(int resId, boolean)`返回到指定ID 的目的地。



### 返回到目的地（点击返回键）

* `NavController.popBackStack()`无参重载，默认返回到上一个目的地。
* `NavController.popBackStack(int resId, boolean)`返回到指定ID 的目的地。



### Fragment 拦截返回键点击事件

```java
@Override
public void onViewCreated(@NonNull View view, @Nullable Bundle savedInstanceState) {
    final NavController navController = findNavController(view);

    requireActivity()
        .getOnBackPressedDispatcher()
        .addCallback(getViewLifeCycleOwner(), new OnBackPressedCallback(true) {
        @Override
        public void handleOnBackPressed() {
            navController.popBackStack();
        }
    });
}

```



### 引用其他模块或库中的图表

navigation_other.xml

```xml
<navigation
    android:id="@+id/navigation_other">
    
    <fragment 
        android:id="@+id/fragment_other"/>
</navigation>
```



navigation_main.xml

```xml
<navigation>
    
    <include app:graph="@navigation/navigation_other" />
    
    <fragment>
        <action
            app:destination="@id/fragment_other"/>
    </fragment>
</navigation>
```



## Safe Args

### 添加依赖

project:build.gradle

```
buildscript {
    repositories {
        google()
    }
    dependencies {
        def nav_version = "2.3.0-alpha01"
        classpath "androidx.navigation:navigation-safe-args-gradle-plugin:$nav_version"
    }
}
```



app:build.gradle

```
/*Java 或Java、Kotlin 混合*/
apply plugin: "androidx.navigation.safeargs"
/*Kotlin*/
apply plugin: "androidx.navigation.safeargs.kotlin"
```



### 生成操作类（自动）

* 源目的地`SrcFragment`，接收目的地`DstFragment`。
* 源目的地操作类`SrcFragmentDirections`，操作方法`actionSrcFragmentToDstFragment()`，可接收定义的参数，返回`NavDirections`对象。