# 软件工程实训任务一：代码规范与标注 —— 实训报告

> 项目仓库：https://github.com/jummy12138/world-of-zuul-1
>
> 样例工程：World of Zuul（基于 Michael Kölling 与 David J. Barnes《Objects First with Java》第 7 章样例）
>
> 报告人：jummy12138

## 1. 阅读和描述样例工程

### 1.1 样例工程概述

World of Zuul 是一款基于文本交互的冒险游戏。玩家在由五个房间（大学正门外、阶梯教室、校园酒吧、计算机实验室、行政办公室）组成的迷宫中移动与探险，通过输入 `go <direction>`、`help`、`quit` 等命令与游戏交互。

### 1.2 样例工程代码结构分析（原始结构）

样例工程由 5 个核心类组成，各司其职：

| 类 | 职责 |
|---|---|
| `Game` | 游戏主控类：创建房间、连接迷宫、接收命令并分发执行 |
| `Parser` | 解析器：读取用户输入并解析为 `Command` 对象 |
| `Command` | 命令对象：封装命令词与命令参数 |
| `CommandWords` | 命令词表：维护并校验合法命令词 |
| `Room` | 房间类：描述房间及房间之间的出口连接 |

原始类间关系 UML 图如下：

```mermaid
classDiagram
    class Game {
        -Parser parser
        -Room currentRoom
        +play()
        -processCommand(Command) boolean
        -printHelp()
        -goRoom(Command)
        -quit(Command)
    }
    class Parser {
        -CommandWords commands
        -Scanner reader
        +getCommand() Command
        +showCommands()
    }
    class Command {
        -String commandWord
        -String secondWord
        +getCommandWord() String
        +getSecondWord() String
        +isUnknown() boolean
        +hasSecondWord() boolean
    }
    class CommandWords {
        -String[] validCommands
        +isCommand(String) boolean
        +showAll()
    }
    class Room {
        -String description
        -HashMap exits
        +setExit(String, Room)
        +getExit(String) Room
        +getShortDescription() String
        +getLongDescription() String
    }
    Game --> Parser
    Game --> Room
    Parser --> CommandWords
    Parser ..> Command
    Game ..> Command
```

### 1.3 设计缺陷分析

1. **多重 if-else 分派（主要缺陷）**：`Game.processCommand()` 中通过一连串 if-else 将命令词分派到不同的处理方法。每新增一个命令都要在这堆分支中再插入一个 if 分支，方法会随功能扩展不断膨胀，违反开放封闭原则（OCP）。
2. **魔法字符串散落各处**：命令词以字符串字面量形式同时出现在 `CommandWords.validCommands` 数组和 `Game.processCommand()` 的 if 判断中，一旦修改命令词字符串，多处需要同步修改，易漏改。
3. **`Command` 使用 null 值表达"未知命令"**：以 `commandWord == null` 作为未知命令的标志，调用方必须显式判空，容易产生空指针隐患，语义也不清晰。
4. **`Parser` 输入源硬编码**：`Parser` 内部固定使用 `System.in` 构造 `Scanner`，无法注入自定义输入源，导致命令解析逻辑难以进行自动化单元测试。
5. **代码注释不符合 Javadoc 规范**：部分注释缺失或误用 `@param`/`@return` 标签（如将 `@param` 写在字段上、`@return` 描述为"返回 0/1"而非 true/false），存在错别字与空注释。

## 2. 标注样例工程中的代码

> 说明：本文中的 UML 图同时提供 PlantUML 源文件，位于 `docs/uml/` 目录
> （`class-diagram-before.puml`、`class-diagram-after.puml`），可在 IntelliJ IDEA
> 中安装 PlantUML Integration 插件打开并导出 PNG 图片.

基于 Javadoc 规范，对样例工程全部源代码进行了包、类、字段、方法、参数、返回值及关键代码片段层次的注释标注，主要内容包括：

- **包层次**：在 `package-info.java` 中编写包级文档，说明包职责与主要类分工；
- **类层次**：为每个类编写类级 Javadoc，说明职责、设计意图与用法；
- **方法层次**：为所有公开方法补充 `@param`、`@return` 说明，并解释关键算法步骤；
- **代码片段层次**：对关键逻辑（如命令解析的两词切分、出口查询等）补充行内注释。

标注工作分两个提交完成：`docs: 完善 Room/Command/CommandWords 的 Javadoc 标注` 与 `docs: 完善 Game/Parser/Main/package-info 的 Javadoc 标注`。

## 3. 扩充和维护样例工程

### 3.1 改进方案一：以命令模式重构多重 if-else 分派（核心改进）

**设计思路**：采用命令模式（Command Pattern）对 `processCommand()` 中的多重 if-else 结构进行重构，将"命令的识别、创建与执行"从游戏主控逻辑中解耦：

1. `Command` 重构为抽象基类，声明统一的 `execute(Game)` 方法；
2. 引入枚举 `CommandWord`，每个枚举常量既代表一个合法命令词，又通过函数式接口 `CommandFactory` 充当命令工厂（工厂 + 策略职责组合）；
3. `go`、`help`、`quit`、未知命令分别实现为 `GoCommand`、`HelpCommand`、`QuitCommand`、`UnknownCommand` 子类；
4. `CommandWords` 改为基于 `HashMap<String, CommandWord>` 的命令词映射表，在构造时自动登记枚举中定义的全部合法命令词；
5. `Game.processCommand()` 从数十行 if-else 分支精简为一行多态调用：`return command.execute(this);`

**改进效果**：

- 新增命令只需两步：编写新的 `Command` 子类 + 在 `CommandWord` 枚举中注册一个常量，**主控逻辑零修改**；
- 消除了魔法字符串的分散使用，命令词在枚举中单一数据源维护；
- 以 `UnknownCommand` 类取代 null 语义，调用方无需判空；
- 各类职责单一，符合单一职责原则（SRP）与开放封闭原则（OCP）。

改进后的类间关系 UML 图如下：

```mermaid
classDiagram
    class Game {
        -Parser parser
        -Room currentRoom
        +play()
        +processCommand(Command) boolean
        +printHelp()
        +goRoom(Command)
        +look()
        +quit(Command) boolean
        +getCurrentRoom() Room
    }
    class Parser {
        -CommandWords commands
        -Scanner reader
        +getCommand() Command
        +showCommands()
    }
    class Command {
        <<abstract>>
        #String secondWord
        +getSecondWord() String
        +hasSecondWord() boolean
        +execute(Game) boolean
    }
    class CommandWord {
        <<enumeration>>
        GO
        HELP
        LOOK
        QUIT
        UNKNOWN
        +toString() String
        +createCommand(String) Command
    }
    class CommandWords {
        -HashMap validCommands
        +getCommandWord(String) CommandWord
        +isCommand(String) boolean
        +showAll()
    }
    class Room {
        -String description
        -HashMap exits
        +setExit(String, Room)
        +getExit(String) Room
        +getLongDescription() String
    }
    Command <|-- GoCommand
    Command <|-- HelpCommand
    Command <|-- LookCommand
    Command <|-- QuitCommand
    Command <|-- UnknownCommand
    CommandWord ..> Command : 创建
    Game ..> Command : 执行
    Game --> Parser
    Game --> Room
    Parser --> CommandWords
    CommandWords ..> CommandWord
```

### 3.2 改进方案二：扩充 look 命令

作为对重构方案的验证，新增 `look` 命令：玩家输入 `look` 即可查看当前房间的完整描述与所有出口。

由于采用了命令模式，本次扩充**仅新增 1 个 `LookCommand` 类、在 `CommandWord` 枚举中注册 1 个常量**，`Game` 主控逻辑、`CommandWords` 命令词表均无需改动，help 命令自动展示新命令。充分验证了重构后新命令加入的便利性。

### 3.3 改进方案三：Parser 支持注入输入源

为 `Parser` 增加 `Parser(InputStream source)` 构造方法，允许在单元测试中注入模拟输入，也使游戏支持重定向输入源，提高了代码的可测试性。

## 4. 单元测试

基于 JUnit 5 为重构后的代码编写了 6 个测试类、共 37 个测试用例，全部通过：

| 测试类 | 用例数 | 覆盖内容 |
|---|---|---|
| `GameTest` | 10 | 初始位置、go 移动（正常/缺方向/无出口）、quit 退出、命令处理返回值、look 输出 |
| `ParserTest` | 9 | 各类命令解析、未知命令、空输入、多词忽略、连续多行解析 |
| `CommandTest` | 5 | 命令参数存取、未知/帮助/退出命令的执行结果 |
| `CommandWordsTest` | 5 | 合法命令词校验、枚举映射、未知词处理、命令词展示 |
| `RoomTest` | 5 | 房间描述、出口设置/覆盖/查询、完整描述格式 |
| `CommandWordTest` | 3 | 命令词字符串映射、命令工厂创建类型、参数传递 |

测试执行方式：`mvn test`，测试结果如下：

```
Tests run: 37, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

## 5. 软件过程与版本管理

开发过程遵循"小步提交、及时同步"的原则，本地开发与远程同步交替进行，通过 git 保留完整的软件过程痕迹。主要提交节点（更多细节见仓库提交历史）：

| 阶段 | 提交说明（类型） |
|---|---|
| 导入基线 | `chore: 导入 world-of-zuul 样例工程基线模板` |
| 工程化 | `build: 引入 Maven 构建配置并规范工程目录结构` |
| 代码标注 | `docs: 完善 Room/Command/CommandWords 的 Javadoc 标注` 等 |
| 设计重构 | `refactor: 以命令模式重构 processCommand 多重 if-else 分派` |
| 功能扩充 | `feat: 扩充 look 命令查看当前房间信息，验证命令模式可扩展性` |
| 单元测试 | `test: 添加 JUnit5 单元测试共 37 个用例覆盖核心逻辑` |
| 报告文档 | `docs: 编写实训报告 REPORT.md`、`docs: 编写项目说明 README.md` |

提交信息遵循 Conventional Commits 规范（chore/build/docs/refactor/feat/test 前缀 + 中文摘要），便于回溯变更意图。

## 6. 代码规范与质量保障

- 统一采用 Javadoc 注释规范，覆盖包/类/方法/参数/返回值层次；
- 采用 Maven 标准工程结构（`src/main/java`、`src/test/java`），构建、测试可一键执行；
- 方法参数统一 `final` 修饰，体现不可变性约束；
- 命名遵循 Java 惯例（类名 PascalCase、方法/字段 camelCase）；
- 通过 `mvn test` 进行持续验证，保证每次改动后行为正确。

## 7. AI 辅助开发说明

本实训任务在开发过程中使用了 AI 编程助手（Qoder）辅助完成以下工作：

- 样例代码的结构分析与设计缺陷梳理；
- 命令模式重构方案的设计与代码实现；
- Javadoc 注释标注的起草与统一；
- JUnit 5 单元测试用例的设计与编写；
- 本报告与项目文档的起草。

所有 AI 生成的代码与文档均经本人逐行审查、编译验证与测试确认，并对设计原理（命令模式、工厂与策略职责、枚举与函数式接口的结合）进行了学习与理解。最终成果与本人的设计决策保持一致。
