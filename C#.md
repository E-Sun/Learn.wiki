# C#

### 概念

C#（C-sharp）是一个事件驱动的、完全面向对象的可视化编程语言，从C、C++和Java发展而来，可以开发基于.NET、WinForm的应用程序。



C#应用程序分类：

* 用于捕获、分析和处理数据的业务应用程序
* 可以从Web 浏览器访问的动态Web 应用程序
* 2D 和3D 游戏
* 金融和科研应用程序
* 基于云的应用程序
* 移动应用程序



C#标准控件根据其应用环境分为两类：

* Windows Form控件（用于Windows应用程序的开发）
* Web窗体控件（用于Web应用程序的开发）



IDE：Visual Studio(.NET Core)

文件名：*.cs



.NET开源库：www.nuget.org



### 编码

* C#对大小写敏感。
* C#命令末尾带分号";"。
* "//"单行注释，"/* */"多行注释。
* "()"方法调用运算符，跟在方法名之后。
* "."成员访问运算符，出现在类名和方法名之之间，将类名和方法名分隔。
* ";"语句运算符的结尾，指示编译器已完成命令的输入。
* "m"小数文本后缀，表示十进制（可包含小数）类型的数值。
* 方法存在于类中，类是一种存储和组织执行类似操作的所有方法的方法。
* 语句是C#中的完整命令。



### 数据类型

* int 整数
* decimal 浮点数（带小数的）
* char 单字母数字字符
* string 字符串文本（用于演示而不是计算的字词、短语或任何字母数字数据）
* bool 状态值（取值：true/false，输出：True/False）



### 数据

* 向应用程序添加决策逻辑时，使用bool 类型值，对表达式进行计算，得出结果true 或false。
* 数据来源：键盘输入、文件或Internet。
* 对数字值执行数学运算时，应使用"int"或"decimal"。仅将数据用于演示或引用目的时，应使用"string"或"char"。
* 隐式类型本地变量：var（指示C# 编译器推断数据类型），只能在初始化变量时使用。
* 编译器将以静态方式键入变量，声明时类型锁定，变量无法保存不同数据类型的值。



### 字符转义序列

* `\n`换行符，`\t`制表符，`\r`回车符。
* `\\`单个反斜杠，`\\\`反斜杠，`\'`单引号，`\"`双引号。
* `@`追字字符串指令，在字符串的前面使用（双引号之前），将保留所有空格和字符，无需转义。



### API

输入输出（命名空间：System）

```c#
Console.WriteLine("Hello World!");// 在输出行末尾添加换行符
Console.Write("Hello World!");// 未在输出行末尾添加换行符，下一次输出将打印到同一行。
```



### 异步更新UI

#### 通过Delegate 切换到UI线程调用

* 定义委托类用于更新UI
* 定义委托实例（类的全局变量）
* 实现更新UI的方法（需要和委托类具有相同的签名及返回类型）
* 以更新UI的方法（方法名）作为参数对委托进行实例化
* 将委托传入异步线程，在异步线程中通过委托调用的方法将会在UI线程中执行。Invoke()为同步方法，当前线程将等待UI线程执行完委托后，进行后续逻辑。BeginInvoke()为异步方法，当前线程不等待UI线程执行结果。

```c#
public partial class Form1 : Form
{
    public delegate void ActionWithNoArgsDelegate();// 定义委托类用于更新UI（无参）
    private ActionWithNoArgsDelegate ActionWithNoArgsDelegator;// 定义委托实例
    private void ActionWithNoArgs() {
        // Do something.
    }
    
    public Form1()
    {
        InitializeComponent();
        // 委托实例在其他线程使用，被委托的方法将在当前线程（即：UI线程）执行
        ActionWithNoArgsDelegator = new ActionWithNoArgsDelegate(ActionWithNoArgs);// 实例化委托
        
        await ActionAsync(ActionWithNoArgsDelegator);// 执行异步操作
    }
    
    private async void ActionAsync(ActionWithNoArgsDelegate delegator)
    {
        // 异步操作
        // ...
        BeginInvoke(delegator);
        // Invoke(delegator);
    }
}
```



