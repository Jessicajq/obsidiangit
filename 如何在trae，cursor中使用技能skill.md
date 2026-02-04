[⁠​​‍⁠‌‍​​⁠​‌‍﻿‬﻿⁠‍﻿‬﻿‬​⁠​‬​​﻿​⁠‌‌​​‬‌﻿​​​﻿⁠​​​​‌一文看懂什么是Mcp Server，Tool，Skill - 飞书云文档](https://kxfgae3nvd.feishu.cn/wiki/MgyKwNAeqi03I3kfzmic0umPnDg)
打开终端，输入：

```
npm i -g openskills
```

![image.png](https://raw.githubusercontent.com/Jessicajq/picturesup/main/20260127090139174.png)

如果希望在全局生效，就用这条命令：

```
openskills install anthropics/skills --global
```

![image.png](https://raw.githubusercontent.com/Jessicajq/picturesup/main/20260127090219909.png)



安装成功后，你就会在Cursor、Trae等工具的文件管理区看到 .claude/skills 的文件夹。如我本机是安装在这个路径下：C:\Users\Administrator\.claude\skills

先在项目根目录创建一个 AGENTS.md 文件，然后运行

```
openskills sync
```
确认后按回车键，你选择的 Skills 就会写进之前空白的 AGENTS.md 文档中。它将作为 Cursor、Trae 等 Coding Agent 接下来使用 Skills 的指导文件。Skills 是可以被自动调用的，如果你想手动调用，可以直接在提示词中指定要调用的具体 Skills，比如：

```
调用 frontend-design skills，用HTML开发一个视频剪辑软件的SaaS介绍页，又或者    
调用 fronten-design skills 用HTML创建一个现代化的个人博客网站原型，包含首页、文章详情页、关于页面的完整博客
```
![image.png](https://raw.githubusercontent.com/Jessicajq/picturesup/main/20260127085834076.png)


最后我自己生成了一个管理skills的skill
![image.png](https://raw.githubusercontent.com/Jessicajq/picturesup/main/20260127111811097.png)
