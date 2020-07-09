# shell 命令

## sed

```bash
# 替换
sed '2s/dog/cat/' data.txt # 只替换第二行的dog
sed '2,3s/dog/cat/' data.txt # 只替换第二、三行的dog
sed '2,$s/dog/cat/' data.txt # 替换第二行到最后一行的dog

sed '/word/s/dog/cat/' data.txt # 替换包含word单词的行中的dog

# 命令组合
sed '3,${s/dog/cat/ s/firfox/chrome/}' data.txt

# 删除
sed '1d' data.txt # 删除第一行；前面没有数字时，表示删除所有行；
sed '1,2d' data.txt # 删除第一、二行；
sed '2,$d' data.txt # 删除第二行到最后一行；
sed '/num/d' data.txt # 删除包含num的行

# 插入
sed 'i\insert word' data.txt # 在第一行前插入'insert word'字符
sed 'a\insert word' data.txt # 在第一行后插入'insert word'字符

# 修改
sed '3c\this is change line' data.txt # 替换第三行字符
sed '/word/c\this is change line'
```

## awk

## crontab
