# 第7章：滥用数据库和文件系统

## 摘要

既然我们已经介绍了用于主动服务探测、命令与控制以及其他恶意活动的大多数常见网络协议，现在让我们把重点转向一个同样重要的主题：数据掠夺（data pillaging）。

虽然数据掠夺可能不像初始漏洞利用、网络横向移动或权限提升那样令人兴奋，但它是整个攻击链中的关键一环。毕竟，我们常常需要数据才能进行那些其他活动。通常，这些数据对攻击者来说有实际价值。虽然攻陷一个组织令人兴奋，但数据本身往往才是攻击者的丰厚战利品，也是组织的致命损失。

根据你读的研究不同，2020 年一次数据泄露大约会让一个组织损失 400 万到 700 万美元。IBM 的一项研究估计，每条被盗记录会给组织带来 129 到 355 美元的损失。见鬼，黑帽黑客在地下市场上以每张 7 到 80 美元的价格出售信用卡，就能赚一大笔钱（[http://online.wsj.com/public/resources/documents/secureworks_hacker_annualreport.pdf](http://online.wsj.com/public/resources/documents/secureworks_hacker_annualreport.pdf)）。

仅 Target 数据泄露事件就导致 4000 万张银行卡被盗。在某些情况下，Target 的卡以每张高达 135 美元的价格出售（[http://www.businessinsider.com/heres-what-happened-to-your-target-data-that-was-hacked-2014-10/](http://www.businessinsider.com/heres-what-happened-to-your-target-data-that-was-hacked-2014-10/)）。那是相当赚钱的。我们绝不提倡这种行为，但道德指南针有问题的人确实能通过掠夺数据赚到大钱。

关于这个行业和各种在线文章的引用就说到这里，让我们开始掠夺吧！在本章中，你将学习如何配置并写入各种 SQL 和 NoSQL 数据库的数据，以及如何通过 Go 连接这些数据库并与之交互。我们还将演示如何创建数据库和文件系统的数据挖掘器，用来搜索暗示有价值信息的关键指示符。

## 使用 Docker 配置数据库

在本节中，你将安装各种数据库系统，然后写入本章掠夺示例中要用的数据。只要可能，就在 Ubuntu 18.04 虚拟机上使用 Docker。Docker 是一个软件容器平台，能让应用程序的部署和管理变得容易。你可以把应用程序及其依赖打包在一起，使部署变得简单直接。容器与操作系统相互隔离，以防止污染主机平台。这东西相当漂亮。

本章会为你要用的数据库使用各种预构建的 Docker 镜像。如果还没有安装 Docker，请先安装。Ubuntu 的安装说明见 [https://docs.docker.com/install/linux/docker-ce/ubuntu/](https://docs.docker.com/install/linux/docker-ce/ubuntu/)。

### 安装 MongoDB 并写入数据

MongoDB 是本章唯一用到的 NoSQL 数据库。与传统关系数据库不同，MongoDB 不通过 SQL 通信，而是使用易于理解的 JSON 语法来检索和操作数据。专门讲解 MongoDB 的书已经有很多本，完整讲解显然超出了本书的范围。现在，你只需要安装 Docker 镜像并写入假数据。

与传统 SQL 数据库不同，MongoDB 是无模式的（schema-less），也就是说，它不遵循用于组织表数据的预定义的严格规则系统。这也是你在清单 7-1 中只看到 `insert` 命令而没有任何模式定义的原因。首先，用下面的命令安装 MongoDB 的 Docker 镜像：

```bash
$ docker run --name some-mongo -p 27017:27017 mongo
```

该命令从 Docker 仓库下载名为 `mongo` 的镜像，启动一个名为 `some-mongo` 的新实例（实例名是任意的），并把本地的 27017 端口映射到容器的 27017 端口。端口映射是关键，因为它让我们能直接从操作系统访问数据库实例；没有它，数据库实例就无法访问。

通过列出所有运行中的容器，检查容器是否自动启动：

```bash
$ docker ps
```

万一容器没有自动启动，执行下面的命令：

```bash
$ docker start some-mongo
```

`start` 命令应该能让容器跑起来。

容器启动后，用 `run` 命令连接到 MongoDB 实例，并给它传入 MongoDB 客户端，这样就可以和数据库交互并写入数据：

```bash
$ docker run -it --link some-mongo:mongo --rm mongo sh \
  -c 'exec mongo "$MONGO_PORT_27017_TCP_ADDR:$MONGO_PORT_27017_TCP_PORT/store"'
>
```

这个神奇的命令会运行第二个一次性的 Docker 容器，其中装有 MongoDB 客户端二进制文件——所以不必在主机操作系统上安装该文件——并用它连接到 `some-mongo` 容器中的 MongoDB 实例。在这个例子中，你连接的是名为 `test` 的数据库。（译注：命令中实际连接的是 `store` 数据库。）

在清单 7-1 中，你向 `transactions` 集合插入一个文档数组。（根路径 `/` 下的所有代码清单都位于所提供的 GitHub 仓库 [https://github.com/blackhat-go/bhg/](https://github.com/blackhat-go/bhg/) 中。）

```javascript
> db.transactions.insert([
  {
    "ccnum": "4444333322221111",
    "date": "2019-01-05",
    "amount": 100.12,
    "cvv": "1234",
    "exp": "09/2020"
  },
  {
    "ccnum": "4444123456789012",
    "date": "2019-01-07",
    "amount": 2400.18,
    "cvv": "5544",
    "exp": "02/2021"
  },
  {
    "ccnum": "4465122334455667",
    "date": "2019-01-29",
    "amount": 1450.87,
    "cvv": "9876",
    "exp": "06/2020"
  }
]);
```

*清单 7-1：将 transactions 插入 MongoDB 集合（[/ch-7/db/seed-mongo.js](https://github.com/blackhat-go/bhg/blob/master/ch-7/db/seed-mongo.js)）*

就是这样！现在你已经创建了 MongoDB 数据库实例，并写入了一个包含三个假文档的 `transactions` 集合，供后面查询使用。查询部分稍后再讲，但首先你应该知道如何安装传统 SQL 数据库并写入数据。

### 安装 PostgreSQL 和 MySQL 并写入数据

PostgreSQL（也叫 Postgres）和 MySQL 可能是最常见、最知名、企业级质量的两个开源关系数据库管理系统，二者都有官方的 Docker 镜像。由于它们相似，安装步骤也大体重叠，所以我们把两者的安装说明放在一起介绍。

首先，与上一节中的 MongoDB 示例大致相同，下载并运行相应的 Docker 镜像：

```bash
$ docker run --name some-mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=password -d mysql
$ docker run --name some-postgres -p 5432:5432 -e POSTGRES_PASSWORD=password -d postgres
```

容器构建完成后，确认它们是否在运行；如果没有运行，可以通过 `docker start name` 命令启动。

接下来，使用相应的客户端连接到容器——同样使用 Docker 镜像，以避免在主机上安装任何额外的文件——然后创建数据库并写入数据。清单 7-2 是 MySQL 的相关逻辑。

```bash
$ docker run -it --link some-mysql:mysql --rm mysql sh -c \
'exec mysql -h "$MYSQL_PORT_3306_TCP_ADDR" -P"$MYSQL_PORT_3306_TCP_PORT" \
-uroot -p"$MYSQL_ENV_MYSQL_ROOT_PASSWORD"'
mysql> create database store;
mysql> use store;
mysql> create table transactions(ccnum varchar(32), date date, amount float(7,2),
    -> cvv char(4), exp date);
```

*清单 7-2：创建并初始化 MySQL 数据库*

该清单与后面的清单一样，会启动一个一次性的 Docker shell，执行相应的数据库客户端二进制文件。它创建并连接到名为 `store` 的数据库，然后创建名为 `transactions` 的表。这两个清单是相同的，只是针对不同的数据库系统做了调整。

清单 7-3 是 Postgres 的逻辑，语法与 MySQL 略有不同。

```bash
$ docker run -it --rm --link some-postgres:postgres postgres psql -h postgres -U postgres
postgres=# create database store;
postgres=# \connect store
store=# create table transactions(ccnum varchar(32), date date, amount money, cvv
        char(4), exp date);
```

*清单 7-3：创建并初始化 Postgres 数据库*

在 MySQL 和 Postgres 中，插入 transactions 的语法是相同的。例如，在清单 7-4 中可以看到如何向 MySQL 的 `transactions` 集合中插入三个文档。

```sql
mysql> insert into transactions(ccnum, date, amount, cvv, exp) values
    -> ('4444333322221111', '2019-01-05', 100.12, '1234', '2020-09-01');
mysql> insert into transactions(ccnum, date, amount, cvv, exp) values
    -> ('4444123456789012', '2019-01-07', 2400.18, '5544', '2021-02-01');
mysql> insert into transactions(ccnum, date, amount, cvv, exp) values
    -> ('4465122334455667', '2019-01-29', 1450.87, '9876', '2019-06-01');
```

*清单 7-4：向 MySQL 数据库插入 transactions（[/ch-7/db/seed-pg-mysql.sql](https://github.com/blackhat-go/bhg/blob/master/ch-7/db/seed-pg-mysql.sql)）*

试着向你的 Postgres 数据库中插入同样的三个文档。

## 用 Go 连接并查询数据库

既然现在有了各种测试数据库，就可以构建逻辑，用 Go 客户端连接并查询这些数据库了。我们把讨论分为两个主题：一个是 MongoDB，另一个是传统 SQL 数据库。

### 查询 MongoDB

尽管 Go 有出色的标准 SQL 包，但它并没有维护类似的、用于与 NoSQL 数据库交互的包。相反，你需要依赖第三方包来方便地交互。与其逐个检阅各个第三方包的实现，不如只专注于 MongoDB。我们将使用 mgo（发音为 mango）这个数据库驱动。

使用下面的命令安装 mgo 驱动：

```bash
$ go get gopkg.in/mgo.v2
```

现在可以建立连接并查询 `store` 集合（相当于表），所需代码比稍后创建的 SQL 示例代码还要少（参见清单 7-6）。

```go
package main

import (
	"fmt"
	"log"

	mgo "gopkg.in/mgo.v2"
)

type Transaction struct { ❶
	CCNum      string  `bson:"ccnum"`
	Date       string  `bson:"date"`
	Amount     float32 `bson:"amount"`
	Cvv        string  `bson:"cvv"`
	Expiration string  `bson:"exp"`
}

func main() {
	session, err := mgo.Dial("127.0.0.1") ❷
	if err != nil {
		log.Panicln(err)
	}
	defer session.Close()

	results := make([]Transaction, 0)
	if err := session.DB("store").C("transactions").Find(nil).All(&results); err != nil { ❸
		log.Panicln(err)
	}
	for _, txn := range results { ❹
		fmt.Println(txn.CCNum, txn.Date, txn.Amount, txn.Cvv, txn.Expiration)
	}
}
```

*清单 7-6：连接并查询 MongoDB 数据库（[/ch-7/db/mongo-connect/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-7/db/mongo-connect/main.go)）*

首先，定义一个 `Transaction` 类型，它代表 `store` 集合中的单个文档 ❶。MongoDB 内部表示数据的机制是二进制 JSON，因此要用标记（tag）来定义序列化指令。这里使用标记显式定义二进制 JSON 数据中要用的元素名称。

在 `main()` 函数 ❷ 中，调用 `mgo.Dial()`，通过建立到数据库的连接来创建会话，检查是否发生错误，并延迟调用来关闭会话。然后使用 `session` 变量查询 `store` 数据库 ❸，从 `transactions` 集合中检索所有记录。你把结果保存在名为 `results` 的 `Transaction` 切片中。在底层，结构体标记用于把二进制 JSON 反序列化为你定义的类型。最后，循环遍历结果集并打印到屏幕上 ❹。在这个例子和下一节的 SQL 示例中，输出都类似下面这样：

```bash
$ go run main.go
4444333322221111 2019-01-05 100.12 1234 09/2020
4444123456789012 2019-01-07 2400.18 5544 02/2021
4465122334455667 2019-01-29 1450.87 9876 06/2020
```

### 查询 SQL 数据库

Go 有一个名为 `database/sql` 的标准包，它定义了与 SQL 及类 SQL 数据库交互的接口。基础实现自动包含连接池和事务支持等功能。遵循该接口的数据库驱动会自动继承这些能力，并且由于各驱动之间的 API 保持一致，它们基本上可以互换。无论使用的是 Postgres、MSSQL、MySQL 还是其他驱动，代码中的函数调用和实现都是相同的。这样，在客户端只需改动很少的代码就能方便地切换后端数据库。当然，驱动可以实现特定于数据库的功能，并使用不同的 SQL 语法，但函数调用几乎相同。

基于这个原因，我们只演示如何连接一个 SQL 数据库——MySQL——而把其他 SQL 数据库留给你自己练习。首先使用下面的命令安装驱动：

```bash
$ go get github.com/go-sql-driver/mysql
```

然后，你可以创建一个基本的客户端来连接数据库，并从 `transactions` 表中检索信息，代码见清单 7-7。

```go
package main

import (
	"database/sql" ❶
	"fmt"
	"log"

	_ "github.com/go-sql-driver/mysql" ❷
)

func main() {
	db, err := sql.Open("mysql", "root:password@tcp(127.0.0.1:3306)/store") ❸
	if err != nil {
		log.Panicln(err)
	}
	defer db.Close()

	var (
		ccnum, date, cvv, exp string
		amount                float32
	)
	rows, err := db.Query("SELECT ccnum, date, amount, cvv, exp FROM transactions") ❹
	if err != nil {
		log.Panicln(err)
	}
	defer rows.Close()
	for rows.Next() {
		err := rows.Scan(&ccnum, &date, &amount, &cvv, &exp) ❺
		if err != nil {
			log.Panicln(err)
		}
		fmt.Println(ccnum, date, amount, cvv, exp)
	}
	if rows.Err() != nil {
		log.Panicln(err)
	}
}
```

*清单 7-7：连接并查询 MySQL 数据库（[/ch-7/db/mysql-connect/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-7/db/mysql-connect/main.go)）*

代码首先导入 Go 的 `database/sql` 包 ❶。这样你就可以使用 Go 出色的标准 SQL 库接口与数据库交互。你还要导入 MySQL 数据库驱动 ❷。前面的下划线表示匿名导入，也就是说不引入该包导出的类型，但驱动会把自己注册到 `sql` 包中，从而由 MySQL 驱动自己来处理函数调用。

接下来，调用 `sql.Open()` 与数据库建立连接 ❸。第一个参数指定使用哪个驱动——这里是 `mysql`——第二个参数指定连接字符串。然后查询数据库，传入一条 SQL 语句来选取 `transactions` 表中的所有行 ❹，再循环遍历这些行，随后把数据读入变量并打印这些值 ❺。

查询 MySQL 数据库只需要做这些。使用不同的后端数据库，只需要对代码做以下小改动：

1. 导入正确的数据库驱动。
2. 修改传给 `sql.Open()` 的参数。
3. 把 SQL 语法调整为后端数据库所需的风格。

在可用的几种数据库驱动中，许多是纯 Go 实现，而另有少数驱动使用 `cgo` 进行一些底层交互。可访问 [https://github.com/golang/go/wiki/SQLDrivers/](https://github.com/golang/go/wiki/SQLDrivers/) 查看可用驱动列表。

## 构建数据库挖掘器

在本节中，你将创建一个检查数据库模式（例如列名）的工具，以判断其中的数据是否值得窃取。例如，假设你想找出密码、哈希、社会保障号和信用卡号。与其构建一个庞大的工具去挖掘各种后端数据库，不如为每种数据库分别创建工具，并实现一个定义好的接口，以确保各实现之间的一致性。对本例来说，这种灵活性可能有些过度，但它让你有机会创建可重用、可移植的代码。

接口应该精简，由几个基本类型和函数组成，并且只要求实现一个用来检索数据库模式的方法。清单 7-8 名为 _dbminer.go_，定义了数据库挖掘器的接口。

```go
package dbminer

import (
	"fmt"
	"regexp"
)

❶ type DatabaseMiner interface {
	GetSchema() (*Schema, error)
}

❷ type Schema struct {
	Databases []Database
}

type Database struct {
	Name   string
	Tables []Table
}

type Table struct {
	Name    string
	Columns []string
}

❸ func Search(m DatabaseMiner) error {
	❹ s, err := m.GetSchema()
	if err != nil {
		return err
	}

	re := getRegex()
	❺ for _, database := range s.Databases {
		for _, table := range database.Tables {
			for _, field := range table.Columns {
				for _, r := range re {
					if r.MatchString(field) {
						fmt.Println(database)
						fmt.Printf("[+] HIT: %s\n", field)
					}
				}
			}
		}
	}
	return nil
}

❻ func getRegex() []*regexp.Regexp {
	return []*regexp.Regexp{
		regexp.MustCompile(`(?i)social`),
		regexp.MustCompile(`(?i)ssn`),
		regexp.MustCompile(`(?i)pass(word)?`),
		regexp.MustCompile(`(?i)hash`),
		regexp.MustCompile(`(?i)ccnum`),
		regexp.MustCompile(`(?i)card`),
		regexp.MustCompile(`(?i)security`),
		regexp.MustCompile(`(?i)key`),
	}
}

/* Extranneous code omitted for brevity */
```

*清单 7-8：数据库挖掘器的实现（[/ch-7/db/dbminer/dbminer.go](https://github.com/blackhat-go/bhg/blob/master/ch-7/db/dbminer/dbminer.go)）*

代码首先定义一个名为 `DatabaseMiner` 的接口 ❶。任何实现该接口的类型都需要提供 `GetSchema()` 这一个方法。由于每个后端数据库检索数据库模式的逻辑可能各不相同，因此期望每个具体工具都能以适合其后端数据库和所用驱动的方式实现该逻辑。

接下来，定义一个 `Schema` 类型，它由此处定义的几个子类型组成 ❷。你将用 `Schema` 在逻辑上表示数据库模式，即数据库、表和列。你可能已经注意到，接口定义中的 `GetSchema()` 函数要求实现返回一个 `*Schema`。

现在，定义一个名为 `Search()` 的函数 ❸，其中包含大部分逻辑。`Search()` 函数期望在调用时传入一个 `DatabaseMiner` 实例，并把该挖掘器的值保存在名为 `m` 的变量中。函数首先调用 `m.GetSchema()` 来检索数据库模式 ❹。然后，函数遍历整个模式，在正则表达式（regex）值列表中查找与列名匹配的项 ❺。如果找到匹配，就把数据库模式和匹配的字段打印到屏幕上。

最后，定义一个名为 `getRegex()` 的函数 ❻。该函数使用 Go 的 `regexp` 包编译正则字符串，并返回这些值的切片。正则表达式列表由不区分大小写的字符串组成，用来匹配常见或有趣的字段名，例如 `ccnum`、`ssn` 和 `password`。

有了数据库挖掘器的接口，就可以创建针对具体工具的实现了。先从 MongoDB 数据库挖掘器开始。

### 实现 MongoDB 数据库挖掘器

清单 7-9 中的 MongoDB 工具程序实现了清单 7-8 中定义的接口，同时集成了你在清单 7-6 中构建的数据库连接代码。

```go
package main

import (
	"os"

	"gopkg.in/mgo.v2"
	"gopkg.in/mgo.v2/bson"
	❶ "github.com/bhg/ch-7/db/dbminer"
)

❷ type MongoMiner struct {
	Host    string
	session *mgo.Session
}

❸ func New(host string) (*MongoMiner, error) {
	m := MongoMiner{Host: host}
	err := m.connect()
	if err != nil {
		return nil, err
	}
	return &m, nil
}

❹ func (m *MongoMiner) connect() error {
	s, err := mgo.Dial(m.Host)
	if err != nil {
		return err
	}
	m.session = s
	return nil
}

❺ func (m *MongoMiner) GetSchema() (*dbminer.Schema, error) {
	var s = new(dbminer.Schema)

	dbnames, err := m.session.DatabaseNames() ❻
	if err != nil {
		return nil, err
	}

	for _, dbname := range dbnames {
		db := dbminer.Database{Name: dbname, Tables: []dbminer.Table{}}
		collections, err := m.session.DB(dbname).CollectionNames() ❼
		if err != nil {
			return nil, err
		}

		for _, collection := range collections {
			table := dbminer.Table{Name: collection, Columns: []string{}}

			var docRaw bson.Raw
			err := m.session.DB(dbname).C(collection).Find(nil).One(&docRaw) ❽
			if err != nil {
				return nil, err
			}

			var doc bson.RawD
			if err := docRaw.Unmarshal(&doc); err != nil { ❾
				if err != nil {
					return nil, err
				}
			}

			for _, f := range doc {
				table.Columns = append(table.Columns, f.Name)
			}
			db.Tables = append(db.Tables, table)
		}
		s.Databases = append(s.Databases, db)
	}
	return s, nil
}

func main() {

	mm, err := New(os.Args[1])
	if err != nil {
		panic(err)
	}
	❿ if err := dbminer.Search(mm); err != nil {
		panic(err)
	}
}
```

*清单 7-9：创建 MongoDB 数据库挖掘器（[/ch-7/db/mongo/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-7/db/mongo/main.go)）*

首先导入定义了 `DatabaseMiner` 接口的 `dbminer` 包 ❶。然后定义用于实现该接口的 `MongoMiner` 类型 ❷。为方便起见，定义一个 `New()` 函数来创建 `MongoMiner` 类型的新实例 ❸，它会调用 `connect()` 方法与数据库建立连接 ❹。这部分逻辑本质上是代码的启动部分，连接数据库的方式与清单 7-6 中讨论的类似。

代码中最有趣的部分是 `GetSchema()` 接口方法的实现 ❺。与清单 7-6 中之前的 MongoDB 示例代码不同，现在你检查的是 MongoDB 的元数据：先检索数据库名称 ❻，再遍历这些数据库，检索每个数据库的集合名称 ❼。最后，函数检索原始文档，与典型的 MongoDB 查询不同，这里使用惰性反序列化（lazy unmarshaling）❽。这样你就可以显式地把记录反序列化为通用结构，以便检查字段名称 ❾。如果不使用惰性反序列化，就必须定义一个明确的类型，可能还要使用 `bson` 标记属性，来指示代码如何把数据反序列化到你定义的结构体中。在这里，你不知道（也不关心）字段的类型或结构，只想要字段名称（而不是数据），所以这就是在事先不了解数据结构的情况下反序列化结构化数据的办法。

`main()` 函数以 MongoDB 实例的 IP 地址作为唯一参数，调用 `New()` 函数完成初始化，然后调用 `dbminer.Search()`，把 `MongoMiner` 实例传给它 ❿。回想一下，`dbminer.Search()` 会对收到的 `DatabaseMiner` 实例调用 `GetSchema()`；这会调用你的 `MongoMiner` 实现，创建 `dbminer.Schema`，再用清单 7-8 中的正则表达式列表对它进行搜索。

运行这个工具时，你会得到以下输出：

```bash
$ go run main.go 127.0.0.1
[DB] = store
    [TABLE] = transactions
       [COL] = _id
       [COL] = ccnum
       [COL] = date
       [COL] = amount
       [COL] = cvv
       [COL] = exp
[+] HIT: ccnum
```

你找到了一个匹配！它看起来可能不好看，但完成了任务——成功定位到了有一个名为 `ccnum` 字段的数据库集合。

完成 MongoDB 的实现后，在下一节中，你将对 MySQL 后端数据库做同样的事。

### 实现 MySQL 数据库挖掘器

要让 MySQL 的实现正常工作，需要检查 `information_schema.columns` 表。该表维护着所有数据库及其结构的元数据，包括表名和列名。为了让数据最容易处理，使用下面的 SQL 查询，它去掉了一些内置 MySQL 数据库的信息，这些信息与你的掠夺工作无关：

```sql
SELECT TABLE_SCHEMA, TABLE_NAME, COLUMN_NAME FROM columns
    WHERE TABLE_SCHEMA NOT IN ('mysql', 'information_schema', 'performance_schema', 'sys')
    ORDER BY TABLE_SCHEMA, TABLE_NAME
```

该查询产生类似下面的结果：

```text
+--------------+--------------+-------------+
| TABLE_SCHEMA | TABLE_NAME   | COLUMN_NAME |
+--------------+--------------+-------------+
| store        | transactions | ccnum       |
| store        | transactions | date        |
| store        | transactions | amount      |
| store        | transactions | cvv         |
| store        | transactions | exp         |
--snip--
```

尽管用该查询检索模式信息相当直接，但代码的复杂性来自：在定义 `GetSchema()` 函数时，需要从逻辑上区分并归类每一行。例如，连续的输出行可能属于也可能不属于同一个数据库或表，因此把这些行关联到正确的 `dbminer.Database` 和 `dbminer.Table` 实例，就成了一件有些棘手的事。清单 7-10 定义了该实现。

```go
type MySQLMiner struct {
	Host string
	Db   sql.DB
}

func New(host string) (*MySQLMiner, error) {
	m := MySQLMiner{Host: host}
	err := m.connect()
	if err != nil {
		return nil, err
	}
	return &m, nil
}

func (m *MySQLMiner) connect() error {

	db, err := sql.Open("mysql", ❶ fmt.Sprintf("root:password@tcp(%s:3306)/information_schema", m.Host))
	if err != nil {
		log.Panicln(err)
	}
	m.Db = *db
	return nil
}

func (m *MySQLMiner) GetSchema() (*dbminer.Schema, error) {
	var s = new(dbminer.Schema)

	❷ sql := `SELECT TABLE_SCHEMA, TABLE_NAME, COLUMN_NAME FROM columns
	WHERE TABLE_SCHEMA NOT IN ('mysql', 'information_schema', 'performance_schema', 'sys')
	ORDER BY TABLE_SCHEMA, TABLE_NAME`
	schemarows, err := m.Db.Query(sql)
	if err != nil {
		return nil, err
	}
	defer schemarows.Close()

	var prevschema, prevtable string
	var db dbminer.Database
	var table dbminer.Table
	❸ for schemarows.Next() {
		var currschema, currtable, currcol string
		if err := schemarows.Scan(&currschema, &currtable, &currcol); err != nil {
			return nil, err
		}

		❹ if currschema != prevschema {
			if prevschema != "" {
				db.Tables = append(db.Tables, table)
				s.Databases = append(s.Databases, db)
			}
			db = dbminer.Database{Name: currschema, Tables: []dbminer.Table{}}
			prevschema = currschema
			prevtable = ""
		}

		❺ if currtable != prevtable {
			if prevtable != "" {
				db.Tables = append(db.Tables, table)
			}
			table = dbminer.Table{Name: currtable, Columns: []string{}}
			prevtable = currtable
		}
		❻ table.Columns = append(table.Columns, currcol)
	}
	db.Tables = append(db.Tables, table)
	s.Databases = append(s.Databases, db)
	if err := schemarows.Err(); err != nil {
		return nil, err
	}

	return s, nil
}

func main() {
	mm, err := New(os.Args[1])
	if err != nil {
		panic(err)
	}
	defer mm.Db.Close()

	if err := dbminer.Search(mm); err != nil {
		panic(err)
	}
}
```

*清单 7-10：创建 MySQL 数据库挖掘器（[/ch-7/db/mysql/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-7/db/mysql/main.go)）*

快速浏览一下代码，你很可能会发现，其中很大一部分与上一节中的 MongoDB 示例代码非常非常相似。事实上，`main()` 函数是完全相同的。

启动部分的函数也很相似——只是把与 MongoDB 交互的逻辑改为与 MySQL 交互。注意，这里的逻辑连接到的是 `information_schema` 数据库 ❶，以便能够检查数据库模式。

代码的大部分复杂性都在 `GetSchema()` 的实现中。虽然你可以用单个数据库查询检索到数据库模式信息 ❷，但随后必须遍历结果 ❸，检查每一行，以确定存在哪些数据库、每个数据库中有哪些表、每个表中有哪些列。与 MongoDB 的实现不同，你没有带属性标记的 JSON/BSON 可用来把数据序列化和反序列化为复杂结构；你需要维护变量来跟踪当前行中的信息，并与上一行的数据比较，以判断是否遇到了新的数据库或表。这不是最优雅的解决方案，但能完成任务。

接下来，检查当前行的数据库名称是否与上一行不同 ❹。如果不同，就创建一个新的 `miner.Database` 实例。如果这不是循环的第一次迭代，就把表和数据库添加到 `miner.Schema` 实例中。用类似的逻辑跟踪 `miner.Table` 实例，并把它添加到当前的 `miner.Database` 中 ❺。最后，把每一列添加到 `miner.Table` 中 ❻。

现在，针对你的 Docker MySQL 实例运行程序，确认它是否正常工作，如下所示：

```bash
$ go run main.go 127.0.0.1
[DB] = store
    [TABLE] = transactions
       [COL] = ccnum
       [COL] = date
       [COL] = amount
       [COL] = cvv
       [COL] = exp
[+] HIT: ccnum
```

输出应该与 MongoDB 的输出几乎没有区别。这是因为 `dbminer.Schema` 本身不产生任何输出，产生输出的是 `dbminer.Search()` 函数。这就是使用接口的威力：你可以为关键功能提供特定的实现，同时仍然用单一的标准函数，以可预测、可用的方式处理数据。

在下一节中，你将离开数据库，转而关注文件系统的掠夺。

## 掠夺文件系统

在本节中，你将构建一个工具，它递归地遍历用户提供的文件系统路径，并与一系列有趣的文件名进行匹配，这些文件在后渗透练习中会很有用。这些文件可能包含个人身份信息、用户名、密码、系统登录信息和密码数据库文件等。

该工具专门查看文件名而不是文件内容，并且由于 Go 的 `path/filepath` 包提供了可以轻松遍历目录结构的标准功能，脚本变得简单得多。该工具的代码见清单 7-11。

```go
package main

import (
	"fmt"
	"log"
	"os"
	"path/filepath"
	"regexp"
)

❶ var regexes = []*regexp.Regexp{
	regexp.MustCompile(`(?i)user`),
	regexp.MustCompile(`(?i)password`),
	regexp.MustCompile(`(?i)kdb`),
	regexp.MustCompile(`(?i)login`),
}

❷ func walkFn(path string, f os.FileInfo, err error) error {
	for _, r := range regexes {
		❸ if r.MatchString(path) {
			fmt.Printf("[+] HIT: %s\n", path)
		}
	}
	return nil
}

func main() {
	root := os.Args[1]
	❹ if err := filepath.Walk(root, walkFn); err != nil {
		log.Panicln(err)
	}
}
```

*清单 7-11：遍历并搜索文件系统（[/ch-7/filesystem/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-7/filesystem/main.go)）*

与数据库挖掘的实现相比，文件系统掠夺的设置和逻辑似乎有点过于简单了。与创建数据库实现的方式类似，你定义一个正则表达式列表来识别有趣的文件名 ❶。为了让代码保持精简，我们把列表限制为少数几项，但你可以扩展该列表以适应更实际的用途。

接下来，定义一个名为 `walkFn()` 的函数，它接受一个文件路径和一些额外参数 ❷。该函数遍历正则表达式列表并检查是否匹配 ❸，将匹配项显示到标准输出。`walkFn()` 函数 ❹ 在 `main()` 函数中使用，并作为参数传给 `filepath.Walk()`。`Walk()` 函数期望两个参数——一个根路径和一个函数（这里是 `walkFn()`）——并从作为根路径提供的值开始递归遍历目录结构，对遇到的每个目录和文件调用 `walkFn()`。

工具完成后，切换到桌面并创建以下目录结构：

```bash
$ tree targetpath/
targetpath/
├── anotherpath
│   ├── nothing.txt
│   └── users.csv
├── file1.txt
└── yetanotherpath
    ├── nada.txt
    └── passwords.xlsx

2 directories, 5 files
```

针对同一个 `targetpath` 目录运行你的工具，会产生以下输出，确认代码运行得很出色：

```bash
$ go run main.go ./somepath
[+] HIT: somepath/anotherpath/users.csv
[+] HIT: somepath/yetanotherpath/passwords.xlsx
```

（译注：原书此处的目录名在 `targetpath` 和 `somepath` 之间不一致，实际运行时应传入你创建的目录。）

这就是全部内容。你可以通过加入更多或更具体的正则表达式来改进示例代码。此外，我们鼓励你改进代码，让正则表达式检查只作用于文件名，而不作用于目录。我们鼓励你做的另一项增强，是找出并标记最近修改或访问过的特定文件。这些元数据可以把你引向更重要的内容，包括用作关键业务流程一部分的文件。

## 总结

在本章中，我们深入研究了数据库交互和文件系统遍历，使用 Go 的原生包和第三方库来检查数据库元数据和文件名。对攻击者来说，这些资源往往包含有价值的信息，我们创建了各种工具，用来搜索这些有趣的信息。

在下一章中，你将了解实际的数据包处理。具体来说，你将学习如何嗅探和操纵网络数据包。
