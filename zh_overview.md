# 概述
[Breeze](https://github.com/weibreeze/breeze)是一个跨语言序列化协议与服务描述schema，与protobuf类似，但更加易用并且提供对旧对象的兼容能力。

# 功能
- 支持多语言。提供[Java](https://github.com/weibreeze/breeze), [Golang](https://github.com/weibreeze/breeze-go), [PHP](https://github.com/weibreeze/breeze-php), [CPP](https://github.com/weibreeze/breeze-cpp)等版本实现。
- 提供[Breeze Generator](https://github.com/weibreeze/breeze-generator)可以自动生成多语言代码。
- 高性能、序列化结果更小。
- 简单易用。
- 对已经存在的bean对象提供更好的兼容性，可以直接进行序列化，不需要替换为breeze自动生成的对象。

# 文档索引

* [快速入门](zh_quickstart)

* [自定义Serializer](zh_serializer)

* [实现SerializerResolver](zh_serializerResolver)

* [自动生成Breeze Schema](zh_autoGenSchema)

* [序列化PB对象](zh_serializerPB)

* [协议说明](zh_protocol)