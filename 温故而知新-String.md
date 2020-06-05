1. String类
public final class String
    implements java.io.Serializable, Comparable<String>, CharSequence {
    /** The value is used for character storage. */
    private final char value[];
    ----------省略100行----------
}
我们可以看到， String它是一个不可变字符串final修饰，底层是一个char类型的数组。
2. String  a = "abc" 发生了什么
如果常量池中不存在abc,在运行时常量池中创建新的对象,栈中创建对象的引用a; 若存在直接在栈中创建对象的引用a即可.
3. String  b = new String("abc");
 先在字符串常量池里查找，如果没有"abc"就在字符串常量池里创建了第一个对象；
 通过new关键字，会在堆内存里申请内存空间，创建"abc"即创建了第二个对象；
 所以如果是通过new的方式赋值，那么在堆内存里其实会有两个对象的"abc"；但b最终指向的是new申请的内存空间里的"abc"对象；

可知 a==b return false;
4. String c = "a"+"bc";



