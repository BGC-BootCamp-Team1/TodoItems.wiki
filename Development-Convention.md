# Naming
### constants. 用单独的const class储存
Use uppercase letters with underscores. eg: MAX_ITEM_SAME_DUEDAY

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

# Best practice
1. 不要在循环里调用数据库

2. 遵守架构图进行开发，特别是函数签名与架构图保持一致

3. 优先使用private

4. loop优先使用linq

5. 相近类型的class放在同一个folder里，如exception的类放在同一个exception folder