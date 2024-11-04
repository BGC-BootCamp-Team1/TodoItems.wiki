## Naming
#constants. 
Use uppercase letters with underscores.
集合命名后缀加类型，如itemList,itemMap,itemSet
Dictionary<string, int> wordMap = GetListMap(wordList);
if the type is Dictionary, recommend to use "wordDict" and "GetListDict"
Test naming: Function_Should..._When.., eg: CreateItem_ShouldSetFewestTodoItemsDay_WhenUserProvidedDueDateIsNull
统一一下pr title的格式？

尽量不要在循环里调用数据库
loop优先使用linq

遵守架构图进行开发，特别是函数签名与架构图保持一致。

commit message大小写，Feat or feat?
文件夹建立的标准
相近类型的class放在同一个folder里，如exception的类放在同一个exception folder
重构尽量将loop变成LINQ