meta-egg是一个用于生成Golang工程的脚手架工具。它提供一种了快速创建Golang项目的方法，同时保持灵活性和可扩展性。meta-egg提供了一个标准的框架结构，可以快速地开发出高质量的Golang应用程序。

## 设计理念

meta-egg的设计理念是简单可扩展、快速、数据模型驱动。

- **简单可扩展**：避免臃肿，避免过度设计，框架给出满足80%业务场景的解决方案，未满足的部分由开发者自行对具体的项目进行扩展迭代。
- **快速**：提供了简单的命令，使得开发人员可以快速启动新项目，并获得一个从前到后完整的调用链和可运行的Golang工程。此外，在后续的迭代中，开发人员可以通过非常便捷的方式操纵已有项目的数据模型变更，大大提高开发效率。
- **数据模型驱动**：meta-egg引导开发者把核心关注点放在数据模型，工具负责生成增删改查的基础代码，减轻开发者无谓的工作量。

## 框架设计概要

meta-egg提供了标准分层框架：

- 入口(main)
- 监听服务(HTTP/GRPC)
- 路由(route)
- 中间件(middleware)
- 处理接口(handler)
- 业务处理(usecase & biz)
- 数据存取(repo)
- 数据模型(model)

程序启动到服务监听的工作流如下：

```mermaid
graph TD
A(程序入口) --> B(加载配置)
B --> C(初始化Resource)
C --> D(注册处理接口)
D --> E(启动监听服务)

```

处理用户请求的工作流如下：

```mermaid
graph TD
A(用户请求) --> B(监听服务Accept)
B --> C(路由)
C --> D(中间件)
C --> E(处理接口)
D --> E
E --> F(业务处理)
F --> G(数据存取)
G --> F
```

## 数据模型设计

meta-egg生成新工程后，会生成文件 `_manifest/<project_name>.xml` 。meta-egg会根据此文档里的配置，生成sql、model代码、repo代码等。换而言之，用户应该在此文件内，设计和配置数据模型。

该xml遵循meta_egg.dtd的约定。下面会列举个别比较关键的配置项。

- **project**
    - **name** 项目名，会影响工程名，以及编译后的可执行程序的文件名
    - **go_module** 将影响go.mod里的module
    - **go_version** 将影响go.mod里的go版本
    - **server_type** 可选的有HTTP | GRPC | ALL，代表新建工程的时候自动创建该类型的服务代码。
- **database**
    - **name** 数据库名
    - **type** 可选的有MySQL | TiDB | PostgreSQL，代表选择的数据库类型，会影响生成的sql，以及个别字段类型对应的go type
- **table**
    - **name** 数据库表名
    - **type** 可选的有META | DATA | BR | RL，代表数据库表在模型关系中的类型。
        - **META** 元数据表，不随用户行为而改变。其 **ID** 拥有可预期的稳定性，一旦使用不可回收再做它用。比如：性别可以有“男” | “女” | “未知”，分别占用 ID 1 | 2 | 3，假如因为业务需要，需要丢弃 “未知”，增加一个“疑似女性”，那么可将“未知”标记为弃用（软删除），同时为”疑似女性“赋予ID 4。我们认为，不应该在使用enum这种类型的字段，应该使用META表和外链的方案来达到同样的目的，并保留扩展性。
        - **DATA** 实体表，实体是一个产品的数据模型里核心的组成部分，比如：用户，订单，电站等。一般情况下，实体会拥有自己的增删改查接口，可独立存在，不随其它实体的删除而删除。
        - **BR** 二元关系表，连接两个存在多对多的关系的实体表。比如，商品和标签之间，存在多对多关系，那么应该在创建一个二元关系表，把商品和标签关联起来。
        - **RL** 附属数据表。比如用户的手机号，手机号的概念过于轻薄，无法支撑其成为一个实体，而是依附在用户上作为附属数据，允许一个用户拥有多个手机号。RL表的数据一般不会单独查询，而是作为实体表的扩展属性，比如查询用户时连同手机号一起返回；修改和删除同理。
- **column**
    - **name** 数据表字段名
    - **type** 字段类型，可选值比较多(详见meta_egg.dtd)，大部分跟常见数据库字段类型一致，如BIGINT、VARCHAR之类。这里着重介绍几个特殊类型。
        - **_ID** 默认的主键类型，实际上是bigint(unsigned)
        - **_FID** 默认的外链类型，实际上是bigint(unsigned)
        - **_SMT** META表的语义字段，实际上是CHAR
        - **_BOOL** 布尔类型，在MySQL类的数据库内是tinyint，在PostgreSQL中是bool
        - **_ME_CREATE** 代表创建者，在repo层的create方法内，会自动从context里取出当前操作的用户的ID，并填入该字段
        - **_ME_UPDATE** 代表更新者，在repo层的update方法内，会自动从context里取出当前操作的用户的ID，并填入该字段
        - **_ME_DELETE** 代表删除者，只针对软删除的场景有效，在repo层的delete方法内，会自动从context里取出当前操作的用户的ID，并填入该字段
        - **_TIME_CREATE** 代表创建时间，当字段名为 `created_at` 时，gorm库会在创建record时自动填入当前时间
        - **_TIME_UPDATE** 代表更新时间，当字段名为 `updated_at` 时，gorm库会在创建和更新record时自动填入当前时间
        - **_TIME_DELETE** 代表删除时间，会被设置为软删除标记，NULL表示未删除，有时间值代表已删除
    - **unsigned** 代表数值型字段是否无符号
    - **required** 代表字段是否必填，是则非NULL
    - **index** 代表是否创建普通索引(不可跟unique/fulltext同时为true)
    - **unique** 代表是否创建唯一索引(不可跟index/fulltext同时为true)
    - **fulltext** 代表是否创建全文索引(不可跟index/unique同时为true)
    - **insert_default** 代表默认值
- **foreign_key** 代表外链关系
    - **table** 指定外链到哪个数据库表的主键
- **index** 联合普通索引
    - **index_column** 联合索引所包含的索引
        - **name** 相应的字段名
- **unique** 联合唯一索引
    - **index_column** 联合索引所包含的索引
        - **name** 相应的字段名
- **fulltext** 联合全文索引
    - **index_column** 联合索引所包含的索引
        - **name** 相应的字段名

## 工具使用指南

- **新建工程**
    
    使用meta-egg创建Golang应用程序非常简单。开发人员只需要执行以下命令：
    
    ```bash
    $ meta-egg new
    
    ```
    
    然后按照提示问答提示，回答相应的内容，即可生成一个完整的工程代码。
    
    修改 `_manifest/env.yml` 里的 **db** 配置，以后变更数据模型时，meta-egg可以连接数据库，比对差异，生成增量SQL。
    
    生成好工程后，根据 `[README.md](http://README.md)` 的说明，通过 `make`使工程达到一个可编译可运行的状态。
    
- **变更数据模型，更新工程**
    
    修改过 `_manifest/<project_name>.xml` 后，执行以下命令生成增量SQL：
    
    ```bash
    $ meta-egg db -e _manifest/<project_name>.xml
    ```
    
    在 `_manifest/sql/` 里会生成三个文件：
    
    ```sql
    inc.sql  --------------------------------- 增量SQL
    meta-data.sql  --------------------------- META表的数据的插入SQL
    schema.sql  ------------------------------ 完整的数据库结构SQL
    ```
    
    其中， `inc.sql`的内容，请人工仔细校对，确认无误，再手工在数据库中执行，避免失误损坏数据。
    
    至于 `meta-data.sql` 和 `schema.sql` 可拷贝到仓库中维护起来。对于新工程，可执行 `schema.sql` 创建数据库。
    
    接着，开发人员可执行以下命令，更新数据模型对应的 `gen` 目录下的model层和repo层的代码：
    
    ```bash
    $ meta-egg update -e _manifest/<project_name>.xml
    ```
    

## 框架目录结构说明

如下：

```sql
.
├── api  --------------------------  由protoc生成的API
├── build
│   └── bin  ----------------------  由go build生成的二进制文件
├── cmd  --------------------------  主入口
├── configs  ----------------------  诸如conf.yml之类的配置文件
├── docs  -------------------------  诸如swagger之类的文档
├── gen
│   ├── model  --------------------  meta-egg生成的model层代码
│   └── repo  ---------------------  由meta-egg生成的的repo层代码
├── go.mod
├── go.sum
├── internal
│   ├── biz  ----------------------  业务逻辑，文件名基本与表名相同
│   ├── common
│   │   ├── cerror  ---------------  自定义错误，可以自由定义自己的错误
│   │   ├── constraint  -----------  业务约束，例如时区，时间格式等
│   │   ├── contexts  -------------  上下文，例如会话，追踪等
│   │   └── resource  -------------  资源，例如数据库，redis，grpc客户端等
│   ├── config  -------------------  配置文件的golang结构体，加载配置文件的函数等
│   ├── handler
│   │   ├── grpc  -----------------  GRPC处理接口，文件名基本与表名相同
│   │   └── http  -----------------  HTTP处理接口，文件名基本与表名相同
│   ├── repo  ---------------------  Repo层接口和自定义方法，文件名基本与表名相同
│   ├── server
│   │   ├── grpc  -----------------  GRPC服务，带有中间件
│   │   └── http  -----------------  HTTP服务，带有中间件，路由等
│   └── usecase  ------------------  用例，类似于业务逻辑，但更复杂，需要独立出来
├── LICENSE
├── Makefile
├── _manifest  --------------------  meta-egg的清单文件
├── pkg  --------------------------  公共包
├── proto  ------------------------  Protobuf文件，包括用于自定义错误的xx_error.proto
├── README.md
├── sql  --------------------------  SQL文件，包括用于表结构的schema.sql
└── third_party  ------------------  第三方，例如proto文件，grpc客户端的sdk等
```

## 框架实践建议

- **业务逻辑写在哪里？**
    
    在biz层和usecase层写，不要在repo层写。
    
- **usecase层的不同用例(模块)之间是否可以相互引用？**
    
    原则上不能，避免出现循环引用。如果有引用关系的，请重构把它们合并为一个usecase。
    
- **usecase和biz同属业务逻辑层，它们的区别是什么？**
    
    普通业务系统，简单的增删改查，数据隔离逻辑，联动逻辑等，可以在biz层写。biz层可以被usecase层引用。当我们需要写一些较复杂的模块，比如支持不同登录方式的登录模块，逻辑比较复杂的推理模块，需要用到工厂模式等设计模式的某某模块之类，我们会希望用一个文件夹把模块代码包起来，那么可以作为一个usecase来开发。
    
- **我需要作为client端调用外部服务的接口，相关的代码写在哪里合适？**
    
    放在third_party内比较合适，在这里面封装一个client，有自己的config定义。然后把创建该client实例的代码，放到 `internal/common/resource` 内，即把这个客户端看做一种资源，通过resource传递到各层供调用。
    
- **pkg也是放package的地方，它跟third_party有什么区别？**
    
    pkg一般放置非业务性、通用性的package，而业务性的，比如兄弟业务系统，则应该放在third_party。
    
- **自定义错误码，在哪里定义？**
    
    在proto里有个 `<project_name>_error.proto`文件，定义了若干基础错误码，已经能满足很多报错场景。自定义的错误，请遵循约定，从1001编号开始，添加到这个proto文件中。这个proto文件，可以作为外部查阅本系统错误码的材料。
    
    然后，通过 `make pb` 可以生成相应的go代码。然后在 `internal/common/cerror/cerror.go` 里，增加相应的自定义错误的全局变量，写法请仿照原有的代码。
    
- **依赖的外部服务所产生的错误码，如何跟本系统的错误码结合？**
    
    应该在对该外部服务封装的package内，写一个转换error的函数，把该服务的error code转换成本系统在 `<project_name>_error.proto` 内自定义的error，如果没有能对应的，那么就新增。然后，再调用该外部服务的接口函数内，执行error的转换。
    
- **有一些配置项，不属于resource类的，放在哪里配置，才可以给各层去使用**
    
     `internal/config` 包含所有配置项，所处的层级比较高，不能给下面各层引用。而有些配置项，属于业务性质的约束类配置，比如导出天数限制，定时任务的时间设置等。这些配置需要被业务逻辑层用到。可以在 `internal/common/constraint/config.go` 内定义，这个package是各层都可以引用的。
    
- **手工增加usecase，有哪些注意事项？**
    
    需要仿照已有的usecase，编写新usecase的base.go，定义结构体和相应的New函数。并且在 `internal/usecase/base.go` 内，把新usecase的New函数添加到 ProviderSet 里。然后执行 `make generate` 更新相关的 `wire_gen.go` 。
    
- **假如我需要在cmd使用biz或者usecase，有什么好的建议吗？**
    
    可以参考 `internal/server/http/wire.go` 的写法，创建一个依赖注入，（注意文件头的注释不能少），另外再参考 `internal/server/http/wire_gen.go` ，创建个 wire_gen.go 文件，填入从文件头到 package xxx 的内容。之后，执行 `make generate` ，会自动覆盖生成新的wire_gen.go的内容。希望了解更多，请参考[wire/README.md at main · google/wire · GitHub](https://github.com/google/wire/blob/main/_tutorial/README.md)
    
- **数据库事务要怎么写？**
    
    本框架对数据库事务的支持是非常友好的，可以支持嵌套事务。参考下面的代码示例：
    
    ```go
    func (u *BizService) CreateUser(ctx context.Context, m *model.User) error {
    	err := u.Resource.DB.Transaction(ctx, func(txCtx context.Context) error {
    		err := u.UserRepo.Create(txCtx, m)
    		if err != nil {
    			log.Errorf("fail to create user: %v", err)
    			return cerror.Internal()
    		}
    		return nil
    	})
    
    	return err
    }
    ```
    
- **usecase一定要通过biz层访问repo吗？**
    
    不是必须的，如果对repo的访问，不涉及到太多业务逻辑，仅仅是对数据的存取，可以在usecase层直接调用repo的函数。
    
- **什么情况下才需要自己在repo层写存取接口？**
    
    repo层已经有非常灵活的gets、create、update、delete、count接口，大部分情况下，不再需要自定义新的存取接口。但如果是较为复杂的对数据的存取过程，或者需要被有多处复用的存取过程，可以编写新的存取接口。
    
- **自定义error在哪层进行构造比较好？**
    
    在handler、usecase、biz层。因为自定义error属于业务性质的，所以在出现业务逻辑的层级进行构造比较合适。另外，正如前面所述，对于某些third_party的package，有需要暴露其error类型的，同样需要将它的error转换为当前工程的自定义error。
    

## 总结

meta-egg是一个非常优秀的Golang脚手架工具。它具有快速创建项目的能力、简单可扩展性、标准化的框架结构以及更新数据模型的便捷性等优点。使用meta-egg，开发人员可以专注于应用程序的业务逻辑。如果你是Golang开发人员，强烈建议你使用meta-egg来创建你的下一个项目！