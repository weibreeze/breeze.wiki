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

| 数据类型 | type(1 byte)  | 序列化格式 | 说明 |
|--------|-----------|---------|--------------|
| direct string      | 0x00~0x3E    | type + utf8string    | 长度小于63的字符串使用，不需要使用额外的字节来表示长度|
| string      | 0x3F     | type + size(varInt) + utf8string  | 类型+utf8编码字符串长度+utf8编码的字符串内容|
| direct int32 | 0x40~0x7E  | type |   -16~46之间的数字使用，其中0为0x50 |
|  int32| 0x7F | type + zigzag int32 | 类型+ zigzag编码后的数值 |
|  direct int64| 0x80\~0x97(-0x80~-0x69) | type | -8~15之间的数字使用，其中0为0x88 (-0x78) |
| int64 | 0x98(-0x68) | type + zigzag int64 | 类型+ zigzag编码后的数值 |
| null | 0x99(-0x67) | type | 空对象 |
| true | 0x9a(-0x66) | type | 布尔值true |
| false | 0x9b(-0x65) | type | 布尔值false |
| byte | 0x9c(-0x64) | type + byte | 单字节 |
| bytes | 0x9d(-0x63) | type + length(4byte) + bytes | 字节数组 |
| int16 | 0x9e(-0x62) | type + int16(2byte) |  |
| float32 | 0x9f(-0x61) | type + 4byte |  |
| float64 | 0xa0(-0x60) | type + 8byte |  |
| map | 0xd9(-0x27) | type + elemSize(varInt) + kType1 + key1 + vType1 + value1… | 类型+map中键值对的数量，每对key、value都按各自类型递归序列化 |
| array | 0xda(-0x26) | type + elemSize(varInt) + vType1 + value1 …	 | 同map |
| packed map | 0xdb(-0x25) | type + elemSize(varInt) + kType + vType + untyped key1 + untyped value1+untyped key2 +untyped value2 … | 类型+map键值对数量+key的type+value的type，然后顺序写入不带类型信息的key，value值。特别注意message类型，message的name或者ref index都算在类型中 |
| packed array | 0xdc(-0x24) | type + elemSize(varInt) + vType +untyped value1 + untyped value2+ … | 同packed map |
| schema | 0xdd(-0x23) | reserve |  |
| message | 0xde(-0x22) | type + name(untyped string) + length(4byte) + field index+ field +... | 类型+message 名称+加固定4字节内容长度，message内容部分是非默认值的所有field按 index + field |
| ref message | 0xdf(-0x21) | type + refIndex(varInt) + length(4byte) + content | 类型+ message在本次序列化中出现的index + message内容 |
| direct ref message | 0xe0\~0xff(-0x20~-0x01) | type + length(4byte) + content | 当message 引用的index小于等于32时，type类型计算方法为ref message + index |
| undefined | 0xa1\~0xd8(-0x5f~-0x28) |  | reserve 保留类型编号，方便后续扩展|

# Breeze服务描述
TODO 目前暂未实现。