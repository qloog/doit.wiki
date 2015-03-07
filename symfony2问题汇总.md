## 1.  Can't generate Repository file by existing Entity

### 正确做法：
`php app/console doctrine:generate:entities DoitWebBundle`

### 错误做法：
`php app/console doctrine:generate:entities Doit/WebBundle`

`php app/console doctrine:generate:entities Doit/WebBundle/Entity`