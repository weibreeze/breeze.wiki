# Breeze序列化

## Breeze对象描述

Breeze对象通过Schema进行描述，支持string,int32,int64,int16,byte,bytes,float32,float64,map,array,message等类型。

Schema样例如下：

```java
    option java_package = com.weibo.breeze.demo;
    //option with_package_dir = true;
    package motan;
    
    message TestMsg{
    // message TestMsg(alias=testAlias){ // set message option alias
        int32 myInt = 1;
        string myString = 2;
        map<string, TestSubMsg> myMap = 3;
        array<TestSubMsg> myArray = 4;
        TestSubMsg subMsg = 5;
        MyEnum myEnum = 6;
        array<MyEnum> enumArray = 7;
    }
    
    message TestSubMsg{
        string myString = 1;
        int myInt = 2;
        int64 myInt64 = 3;
        float32 myFloat32 = 4;
        float64 myFloat64 = 5;
        byte myByte = 6;
        bytes myBytes = 7;
        map<string, bytes> myMap1 = 8;
        map<int32, array<int32>> myMap2 = 9;
        array<int32> myArray = 10;
        bool myBool = 11;
    }
    
    enum MyEnum{
        E1 = 1;
        E2 = 2;
        E3 = 3;
    }
    
    service DemoService{
        hello(TestMsg hello, map<int, map<string, array<string>>> param2, string param3)bool;
        getByName(string param1)TestMsg;
    }
```

## Schema 关键字
* option 

option关键字用来设置一些生成代码时的选项，

例如`java_package`选项用来设置生成的java代码的包名。
`with_package_dir`选项设置生成时是否按包名生成对应的文件夹

* package

package用来设置Breeze message的通用包名，这个包名会作为message name的一部分，package+message name需要唯一。

* message

message用来描述一个breeze对象，格式为
```java
message 名称{
    字段类型 字段名=字段编号;
}
```

其中字段类型可以是其他Breeze message。如果是同package下的message只需要写message名就可以，如果不是同package，则需要写包名.message名

如果是array或者是map类型，则需要使用<>来指定内部元素的类型。

* enum
enum用来声明枚举类型，格式为

```java
enum 名称{
    枚举名 = 枚举值;
}
```

* service

service用来描述服务。目前由service自动生成不同语言Motan服务的功能暂未实现。
## 序列化协议格式



# Breeze服务描述