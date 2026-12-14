# README

写啥？我也不知道。

关于我们项目组的一切资料都在这里了，大伙随便翻罢。

我想把samples扔进题面，题包里独立存储tests即可。题包也不用子目录，都扁平放进题包就行。元数据格式应该是：
```json
{
    "title": "A+B Problem",
    "statement" :"statement.md",
    "tasks": [
        {
            "memory": 256, //MiB
            "time": 1000, //ms
            "checker": "standard",
            "score": 100,
            
        }
    ]
}
```