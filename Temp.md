```ko
/**
 * Create by E-Sun 2020/4/24
 */

/**
 * 顶层变量（Java全局变量）
 */
val topA = 1
/**
 * 顶层变量（Java全局变量），必须要有初始值。
 */
var topB = 0

/**
 * 主函数（程序入口）
 */
fun main() {
    println("main")
    printMessage("需要1个参数，无返回值的函数")
    printMessageShorthand("需要1个参数，无返回值的函数的简便写法")
    // 只读局部变量，只能赋值1次。
    val a = 1 // 声明变量时赋值。
    val b : Int // 声明变量时指定类型，稍后赋值。
    b = 1
    // 可以重新赋值的变量
    var c = 2
    c ++
    println("a + b = " + sum(a, b))
    println(c)
    topB = 1
    printTopParam()
    println("将表达式作为函数体、返回值类型自动推断的函数，返回值：${expressionFunction(a, b)}")
    println("将if 表达式作为函数体、返回值类型自动推断的函数，返回值：${ifExpressionFunction(a, b)}")
}

/**
 * 需要1个参数，无返回值的函数
 */
fun printMessage(message: String) : Unit {
    // 字符串模板——字符串中可以通过$引用变量、表达式
    println("$message")
}

/**
 * 需要1个参数，无返回值的函数的简便写法
 */
fun printMessageShorthand(message: String) {
    println(message)
}

/**
 * 需要多个参数，有返回值的函数
 */
fun sum(a: Int, b: Int) : Int {
    return a + b
}

fun printTopParam() {
    println("这是顶层变量：topA = $topA, topB = $topB")
}

/**
 * 将表达式作为函数体、返回值类型自动推断的函数
 */
fun expressionFunction(a: Int, b: Int) = a + b

/**
 * 将if 表达式作为函数体、返回值类型自动推断的函数
 */
fun ifExpressionFunction(a: Int, b: Int) = if (a > b) a else b
```