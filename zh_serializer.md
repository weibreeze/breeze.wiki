# 自定义Serializer
对非Breeze Message的Java对象进行编解码时，可以实现Breeze的[Serializer](https://github.com/weibreeze/breeze/blob/master/breeze-core/src/main/java/com/weibo/breeze/serializer/Serializer.java)接口来指定序列化行为。
## 实现Serializer
  1. 实现Serializer\<T\> 接口
  
  其中T是Serializer可以序列化的类。例如下面的例子，`TestSubObjSerializer`可以实现对[TestSubObj](https://github.com/weibreeze/breeze/blob/master/breeze-core/src/test/java/com/weibo/breeze/test/obj/TestObj.java)类的编解码。
  
  ```java
         public class TestSubObjSerializer implements Serializer<TestSubObj> 
  ```
  
  2. 对非primitive类型的field生成对应的BreezeType
  
  例子中的TestSubObj类有5个field，其中TestSubObj类型和List\<TestSubObj\>类型的成员不是基础类型，需要对它们生成对应的BreezeType来提高编解码的效率。
  当然，如果不使用BreezeType，而是直接使用Breeze的Object读写方法也是可以完成编解码的，只是效率会略低。
  
  生成BreezeType的方法有两种，一种是直接根据类型获取BreezeType，适合非泛型的field；另一种是通过类和field name获取BreezeType，这种方式是通过反射实现的，适合field类型中有泛型的场景。
  
  ```java
          private static BreezeType<TestSubObj> subObjBreezeType;
          private static BreezeType<List<TestSubObj>> listBreezeType;
      
          static {
              try {
                  subObjBreezeType = Breeze.getBreezeType(TestSubObj.class);
                  listBreezeType = Breeze.getBreezeType(TestObj.class, "list");
              } catch (BreezeException ignore) {
              }
          }
  ```
  
  3. 实现writeToBuf方法对需要进行序列化的fields进行编码
  
  Breeze序列化是把field进行编号（index）然后分别序列化每个field，不同语言解码时根据field编号来进行对应的解码。因此，编码时使用对应的BreezeType把要进行序列化的field及其对应index写入buffer即可。
  
  ```java
          public void writeToBuf(TestObj obj, BreezeBuffer buffer) throws BreezeException {
              BreezeWriter.writeMessage(buffer, () -> {
                  subObjBreezeType.writeMessageField(buffer, 1, obj.getSubObj());
                  TYPE_STRING.writeMessageField(buffer, 2, obj.getString());
                  TYPE_INT32.writeMessageField(buffer, 3, obj.getInteger());
                  listBreezeType.writeMessageField(buffer, 4, obj.getList());
              });
          }
  ```
  
  4. 实现readFromBuf方法用于按index对field进行解码。

  解码时，需要实现不同field index对应的解码方法。如下：
  
  ```java
          public TestObj readFromBuf(BreezeBuffer buffer) throws BreezeException {
              TestObj to = new TestObj();
              BreezeReader.readMessage(buffer, (int index) -> {
                  switch (index) {
                      case 1:
                          to.setSubObj(subObjBreezeType.read(buffer));
                          break;
                      case 2:
                          to.setString(TYPE_STRING.read(buffer));
                          break;
                      case 3:
                          to.setInteger(TYPE_INT32.read(buffer));
                          break;
                      case 4:
                          to.setList(listBreezeType.read(buffer));
                          break;
                      default: //skip unknown field
                          BreezeReader.readObject(buffer, Object.class);
                  }
              });
              return to;
          }
  ```
  
  5. 实现getNames方法用来描述序列化对象的message名。
  
  这个名称是不同语言用来识别breeze message的唯一标识。在Serializer注册时，也是通过message名进行注册的，所以需要保证不同类型的message名唯一。

除了类名称外，还可以在后面追加多个别名（alias）用于解码时兼容。例如下面例子中`TestObj`就是别名。
  
  ```java
          public String[] getNames() {
              return new String[]{TestObj.class.getName(), "TestObj"};
          }
  ```
  具体代码可以参考单元测试中的[TestObjSerializer](https://github.com/weibreeze/breeze/blob/master/breeze-core/src/test/java/com/weibo/breeze/test/serializer/TestObjSerializer.java)

## 加载Serializer

自定义的Serializer需要注册才能生效。注册的方法有下面几种：

1. 手动注册
```java
    Breeze.registerSerializer(new TestObjSerializer());
```
2. 自动加载

如果Serializer的命名符合 `类名+BreezeSerializer`的命名规则，则在序列化对应类名的类时，可以自动加载。

比如，自定义的Serializer类名为`MyClassBreezeSerializer`，则在序列化`MyClass`这个类时，这个Serializer不需要注册就可以自动生效。

3. 批量扫描加载

可以使用`@BreezeSerializer`注解，然后通过breeze-autoscan或者breeze-spring模块,进行自动扫描加载。

其中breeze-spring针对使用了spring的项目，breeze-autoscan针对未使用spring的项目。

这两个模块使用时需要在pom中加入对应的dependency。

更多用例可以参考[单元测试](https://github.com/weibreeze/breeze/blob/master/breeze-core/src/test/java/com/weibo/breeze/BreezeRWTest.java)