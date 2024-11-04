# Naming
C#官方：
https://learn.microsoft.com/zh-cn/dotnet/csharp/fundamentals/coding-style/identifier-names

Angular：
https://v17.angular.io/guide/styleguide#service-names
### constants. 用单独的const class储存
Use uppercase letters with underscores. eg: MAX_ITEM_SAME_DUEDAY

### class内部
property 首字母大写

field 下划线加首字母小写

### enum 
新建enum class 后缀不加enum, eg: DueDateSettingOption

### 集合命名后缀加类型
如itemList,itemMap,itemSet

Dictionary<string, int> wordMap = GetListMap(wordList);

if the type is Dictionary, recommend to use "wordDict" and "GetListDict"

### Test naming: Function..._Should..._When...
eg: CreateItem_ShouldSetFewestTodoItemsDay_WhenUserProvidedDueDateIsNull

### pr title:
（alias）（描述）
eg: （Qtang5）Implement user story 2 & 3

### commit message
eg: feat: add modify func and ut

除 fix：和 feat：之外，也可以使用其它提交类型，例如 @commitlint/config-conventional (基于 Angular 约定) 中推荐
的 build:、chore:、ci：、docs:、style：、refactor:、perf：、test：，等等。

。build:用于修改项目构建系统，例如修改依赖库、外部接口或者升级 Node 版本等；

。chore:用于对非业务性代码进行修改，例如修改构建流程或者工具配置等；

。ci:用于修改持续集成流程，例如修改 Travis、Jenkins 等工作流配置；

。docs:用于修改文档，例如修改 README 文件、API 文档等；

。style:用于修改代码的样式，例如调整缩进、空格、空行等；

。refactor:用于重构代码，例如修改代码结构、变量名、函数名等但不修改功能逻辑；

。perf:用于优化性能，例如提升代码的性能、减少内存占用等；

。test:用于修改测试用例，例如添加、删除、修改代码的测试用例等。

https://www.conventionalcommits.org/zh-hans/v1.0.0/

# Best practice
1. 不要在循环里调用数据库

2. 遵守架构图进行开发，特别是函数签名与架构图保持一致

3. 优先使用private

4. loop优先使用linq

5. 相近类型的class放在同一个folder里，如exception的类放在同一个exception folder