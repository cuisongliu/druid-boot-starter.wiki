## 1.0.31

- 设置基本的数据源信息


## 1.0.31.01

- 新增servlet的相关信息


## 1.0.31.02

- 优化servlet的相关信息
- 新增filter的相关信息

## 1.0.31.03

### Bug fix 
- 修复连接数据库的相关信息
### upgrade
- 优化servlet的相关信息
- 优化filter的相关信息
- 新增stat 的相关信息
- 优化文档


## 1.0.31.04

### Bug fix 
- 只要stat已经enable之后会自动初始化filter.
- 按类型拦截配置时候需要配置proxyTargetClass,否则cglib代理的bean如果被stat扫描之后会启动报错
### upgrade
- 新增BeanId拦截配置
- 二者配置可同时配置

## 1.0.31.05

## fix
- 修正aop-type 在yml中list展示的局限性
- 删除maxOpenPreparedStatements属性
- 设置resetEnable为boolean值
- 修改stat的依赖结构和验证规则
- 设置aopTypes为枚举类型限制类型
- 新增pointcut类型则为多个表达式拦截

## 1.0.31.06

- bug fix 修改 方法名正则匹配拦截的验证标签