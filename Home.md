### 环境准备

由于point_script实体只能放入一个js文件，我们只有用rollup打包才能运行

1.首先需要安装yarn，进入[nodejs官网](https://nodejs.org/zh-cn)，下载并安装文件。

2.验证Yarn是否正确安装
```
    yarn --version
```
3.打开终端，进入scripts文件夹，输入以下命令下载rollup
```
    yarn add rollup --dev
```
### 如何使用
1.先设置好path_const.js中的参数，可以在src目录下重新创建一个新的main.js文件，也可用原本的main.js
```
import { NavMesh } from "../navmesh/path_manager";//导入
let pathfinder = new NavMesh();//声明
let path_ini=false;
function init()
{
    if(path_ini)return;
    let start = new Date();
    Instance.Msg("导航初始化中");
    pathfinder.init();
    let end = new Date();
    Instance.Msg(`导航初始化完成,耗时${end.getTime()-start.getTime()}ms`);
    path_ini=true;
}
Instance.OnPlayerChat((event) => {
    const text = (event.text || "").trim().toLowerCase().split(' ')[0];
    if (text === "debug" || text === "!debug")
    {
        init();//初始化
        pathfinder.debug(60);//在游戏中查看debug效果
    }
});
```
2.将PRINT_NAV_MESH设置为false，LOAD_STATIC_MESH设置为false。
2.确认代码没问题后，在终端中输入以下代码打包文件
```
    yarn rollup --config
```

3.在hammer中放入一个point_script实体，文件路径为scripts\output\main.js

4.编译地图，进入地图后，输入debug查看相关效果，如果每一步效果都符合预期，进入下一步，否则尝试调整path_const.js中的Recast设置参数，重新打包，hammer会自动编译，只需要再次输入debug即可查看最新效果。

5.参数符合预期后，将PRINT_NAV_MESH设置为true，控制台待网格建立完成后，控制台会输出网格信息，将其复制保存到path_navemeshstatic.js中的this.Data内。

6.将PRINT_NAV_MESH设置为false，LOAD_STATIC_MESH设置为true。

7.进行寻路检查，通常无需调整Detour设置，在main中添加以下代码

```
let start={x:-896,y:-783,z:117};//改为你自己地图里的
let end={x:351,y:2352,z:-110};//改为你自己地图里的
let ck=false;
Instance.SetThink(() => {
    if(ck==true)
    {
        pathfinder.findPath(start,end);
    }
    Instance.SetNextThink(Instance.GetGameTime()+1/2);
});
Instance.SetNextThink(Instance.GetGameTime()+1/2);
Instance.OnBulletImpact((event)=>{
    end=event.position;
});
Instance.OnPlayerChat((event) => {
    const text = (event.text || "").trim().toLowerCase().split(' ')[0];
    const num=Number((event.text || "").trim().toUpperCase().split(' ')[1]);
    if (text === "debug" || text === "!debug")
    {
        init();
        pathfinder.debug(60);
        ck=true;
    }
    if (text === "c" || text === "!c")
    {
        const p=event.player?.GetPlayerPawn();
        if(p)
        {
            const pos=p.GetAbsOrigin();
            start={x:pos.x,y:pos.y,z:pos.z};
        }
    }
});
```

进入地图，用枪击打你要的终点，每tick会自动绘制路径，输入c或!c，将起点更改为当前玩家的脚下。

tips：绘制路径需手动关闭，在path_manager.js的209行-210行。

8.进行完所有检查后，可以将代码集成到你的代码里了。

小建议：每tick只给一个怪物更新路径，每tick计算所有怪物速度，加速度，以及下一tick位置，最后teleport这个实体。这是最简单移动怪物的方式。