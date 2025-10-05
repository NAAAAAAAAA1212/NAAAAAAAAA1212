```cpp
#include <iostream>
#include <vector>
#define a int
#define B long

using namespace std; // 💩 不管三七二十一用全局命名空间

a main() {
    int x=42;//💩 变量名越短越好
    a y=0;B z=1;//💩 混合类型声明
    int wWidth=640,w_height=480;//💩 混合命名风格
    // 信奥赛选手，熟练掌握 C++ 编程与算法竞赛。💩 用母语写注释
    string name="NAAAAAAAAA1212";
    string status="学生";
    vector<string> tech={"Python","C++","开源工具","创意实验"};
    vector<string> projects={
        "SCP-CN-468-J: 一个充满创意的代码与文化探索项目。",
        "ssh-honeypot: 用 Python 捉 SSH 小偷！",
        "PPicku/H.D.D-System: 参与代码贡献，协作开发新系统。"
    };
    string website="https://www.zengqizhi.eu.org";
    string achievement="2025 年 CSP-J 初赛第 27 名";
    string recommend="trekhleb/state-of-the-art-shitcode: 我认为这是一个非常有学术价值的代码写法。";

    cout<<"👋 Hi, 我是 "<<name<<"！"<<endl;
    cout<<"身份："<<status<<endl;
    cout<<"🏆 成就："<<achievement<<endl;
    cout<<"// 信奥赛选手，熟练掌握 C++ 编程与算法竞赛。"<<endl;
    cout<<"\\n🚀 我的项目精选："<<endl;
    for(auto &p:projects) cout<<"- "<<p<<endl;
    cout<<"- "<<recommend<<endl;
    cout<<"\\n🐍 我的最爱技术："<<endl;
    for(auto &t:tech) cout<<"- "<<t<<endl;
    cout<<"\\n🌐 个人网站："<<website<<endl;
    cout<<"\\n🎉 欢迎交流！无论你想聊项目、Python，C++，还是任何有趣的事——欢迎联系我或者给我的项目点个 star！"<<endl;

    // 💩 创建你不会用的变量
    int unusedVar1,unusedVar2;
    // 💩 不处理错误
    try{
        throw runtime_error("shit happens");
    }catch(...){
        // 啥也不干
    }
    // 💩 你应该有不能到达的代码
    return 0;
    return 2333; // Plan B
}
```

[![State-of-the-art Shitcode](https://img.shields.io/static/v1?label=State-of-the-art&message=Shitcode&color=7B5804)](https://github.com/trekhleb/state-of-the-art-shitcode)

![NAAAAAAAAA1212's GitHub stats](https://github-readme-stats.vercel.app/api?username=NAAAAAAAAA1212&show_icons=true&theme=radical)
