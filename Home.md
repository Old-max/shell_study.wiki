Welcome to the shell_study wiki!

### 合并多个.a文件
`(({`}))`
`(({cd temp;}))`
`(({ar x test1.a;      // 生成多个.o文件}))`
`(({ar x test2.a;      // 生成多个.o文件}))`
`(({ar rx test.a *.o;  // 生成新的.a库，包含test1和test2}))`
`(({`}))`