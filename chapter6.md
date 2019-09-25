最常见的接口回调：
public interface ActionListener {
  void actionPerformed(ActionEvent event){}
}
class timePrinter implements ActionListener{
   public void actionPerformed(ActionEvent event) {
    ...
}
}
ActionListener listener = new timePrinter();
Timer t= new Timer(1000,listener);

lambda表达式：可传递的代码块，可以在以后执行一次或者多次，参数，箭头（->）以及一个代码块{}，可以转换为接口
  lambda中捕获的变量必须实际上是最终变量，变量初始化之后不会再赋新值

内部类（遇到以后再慢慢积累）：
在外围类的作用域外，可以这样引用内部类：OuterClass.InnerClass
内部类静态域必须是final
内部类不能有static方法

局部内部类：在方法中定义一个类，只在某方法中需要用到类对象。你么们和衃public或private进行声明。作用域被限定在声明这个局部类的块中。

代理（初步认识proxy）：
其中有代理对象和一个调用处理器。
newProxyInstance 三个参数，一个类加载器；一个Class对象数组，每个元素都是需要实现的接口；一个调用处理器。
调用处理器要实现invocationHandler接口，实现invoke（Object proxy,Method m,Object[] args）
