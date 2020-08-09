### 跳出多层循环
```
1. 跳出一层循环：
for (int i=0;i<10;i++){
    for(int a=0;a<10;a++){
        break;//跳出a循环，回到i循环
    }
}
2. 跳出两层
labe:for (int i=0;i<10;i++){
    for(int a=0;a<10;a++){
        break labe;//跳出整个循环
    }
}

```