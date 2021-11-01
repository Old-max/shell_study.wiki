Welcome to the shell_study wiki!

### 合并多个.a文件
`
cd temp
ar x test1.a
ar x test2.a
ar rx test.a *.o
`