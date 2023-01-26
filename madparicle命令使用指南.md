以下是`/madparticle`（或`/mp`）指令的所有参数和部分说明。参数名称可能与游戏中略有不同。

对于不熟悉各项的使用者，推荐您注意阅读各`作为参考`。

> <font color=#ff7f50>注意！madparticle和mp指令在理论效果上是几乎相同的，除了以下内容：</font>
>
> - /madparticle将使用默认的Minecraft指令执行系统，这意味着较高的性能消耗，但不会有意外的执行结果。
> - /mp使用经过简化的指令执行步骤，这意味着较低的性能消耗，但可能会产生意外的执行结果，包括但不限于使游戏崩溃、针对此条命令的权限失效等。同时，`whoCanSee (entity)`参数将会被忽略，即强制为`@a`。
> - /mp针对`/execute`只提供有限兼容，即只支持`at [目标选择器]`，对于其他参数则不作支持。
> - 如果其他命令在执行过程中产生了意外的结果（包括但不限于（可能无提示的）执行失败），请检查命令是否以`mp■`开头、或含有`■mp■`（■代表空格）。如果是，请尝试避免使用该命令：MadParticle使用以上两个特征来检测并简化指令执行。

```
/madparticle /mp
//基本信息
targetParticle (Particle) //要模仿的粒子
spriteFrom (MadParticle.SpriteFrom) //贴图选择方式（随机|按时间变化）
lifeTime (int) //持续时间
alwaysRender (InheritableBoolean) //是否忽略最大粒子距离（默认为32格）
amount (int) //单次生成数量
//生成相关
px, py, pz (double) //生成位置
xDiffuse, yDiffuse, zDiffuse (double) //生成位置误差
vx, vy, vz (double) //生成速度
vxDiffuse, vyDiffuse, vzDiffuse (double) //生成速度误差
//运动相关
collision (InheritableBoolean) //是否与方块碰撞
bounceTime (int) //最大碰撞次数
horizontalRelativeCollisionDiffuse,verticalRelativeCollisionBounce (double) //碰撞时水平扩散/垂直反弹系数
friction, afterCollisionFriction (float) //阻力，碰撞后阻力
gravity, afterCollisionGravity (float) //重力，碰撞后重力
xDeflection, zDeflection,xDeflectionAfterCollision, zDeflectionAfterCollision (float) //x,z偏转力
rollSpeed (float) //自转速度
interactWithEntity (InheritableBoolean) //是否被玩家带动
horizontalInteractFactor, verticalInteractFactor (double) //水平扰动系数，垂直扰动系数
//显示相关
renderType (renderType) //渲染模式
r, g, b (double > float) //颜色
bloomFactor (float) //泛光强度
beginAlpha, endAlpha (float) //初始/结束不透明度
alphaMode (MadParticle.ChangeMode) //不透明度变化模式（线性|指数|正弦）
beginScale, endScale (float) //初始/结束缩放
scaleMode (MadParticle.ChangeMode) //缩放变化模式（线性|指数|正弦）
//附加内容
whoCanSee (entity) //能够看到此粒子的玩家
expireThen (madParticle command)//粒子消失时产生新粒子
```

> 注意：
>
> - 下列给出的参考值没有经过交叉验证，可能并不准确。
> - 当Vec3（坐标）类型的参数为整数时，请按需补齐后面的`.0`，而不是只填写整数部分。整数在默认情况下是CenterCorrected，即会被补充+0.5。
> -  `InheritableBoolean`是对bool的包装，除`TRUE`和`FALSE`外，还可以填写`INHERIT`。具体内容参见下文`expireThen`。
> -  下文提到的“未定义行为”，通常不会导致游戏崩溃或错误等严重的后果，只是可能使粒子有着意外的表现。
>

## targetParticle

决定你想要模仿的粒子。MadParticle（以下简称MP）会尝试从你指定的粒子获取贴图并应用。有一些粒子可能不被MP支持，即使输入指令也不会生成粒子。

## spriteFrom

决定MP模仿粒子时选择贴图的方式。`RANDOM`指随机选择一张贴图；`AGE`指粒子的贴图会根据时间而变化，就像`cloud`粒子那样（生物死亡时的白烟。）

## lifeTime, alwaysRender, amount

`lifeTime`决定粒子的持续时间，单位为tick。生成粒子时有随机的上下10%误差。

> 作为参考：在一般情况下，您应该使此值（在达到预期效果的范围内）尽量小，以减少总的粒子数量，减少帧数损失。如果您需要制作长期存在的粒子，也应该结合`amount`来控制粒子总数。

`alwaysRender`决定粒子是否无视最大生成距离。MC原版的最大生成距离为32格。在[Extinguish](https://www.curseforge.com/minecraft/mc-mods/extinguish-by-uss_shenzhou)中，此值被改为了64格。

> 作为参考：在一般情况下，建议保持为`FALSE`，否则可能会有意料之外的帧数损失。

`amount`决定单次执行命令生成的粒子数量。

> 作为参考：在一般情况下，您应该使此值（在达到预期效果的范围内）尽量小，以减少总的粒子数量，减少帧数损失。如果出现了每`tick`产生的每波粒子间距太大的情况，除了增加`amount`，您可以考虑增加各`Diffuse`和`size`。

## x, y, z和vx, vy, vz

x, y, z指定粒子生成时的位置。你可以使用`~`或`^`符号，就像原版指定坐标时一样。

vx, vy, vz指定粒子生成时在各个轴上的速度。斜向粒子可能会花费您一些三角函数知识。

> 在未来推出的GUI辅助工具中，我们可能会加入对方向矢量的编写辅助。
>
> 注意：vx, vy, vz的单位均为 m/tick，这意味着填入的数值可能与您的直觉不太相符。

## x,y,zDiffuse

决定生成粒子时会在多大的范围内生成。

> 作为参考：假设`x`是100，`xDiffuse`是5，则粒子会在x = 95 ~ 105的范围内随机生成。在第一次编写某个命令时，您最好先设定一个较小的值，甚至是`0.0`，以便于检查粒子的表现是否符合您的预期。

## vx,vy,vzDiffuse

决定生成粒子时的速度范围。请注意其单位为m/tick，因此一般不需要太大的值。

> 作为参考：假设`vx`是0.2，`vxDiffuse`是0.02，则生成的粒子在x轴上的速度可能是0.18-0.22间的任何值。如果你想要类似烟花的效果（即从中心扩散），那`vx=0.0, vxDiffuse=0.3`是个不错的尝试起点。在第一次编写某个命令时，您最好先设定一个较小的值，甚至是`0.0`，以便于检查粒子的表现是否符合您的预期。

## collision, bounceTime

`collision`决定粒子是否会与方块发生碰撞。

`bounceTime`决定粒子碰撞的次数，在超过此次数后不再进行碰撞判定。

> 作为参考：一般情况下，此值建议在4以下。专门要表现跳动等时除外。

> 值得注意的是，由于不同粒子贴图之间的差异，碰撞很有可能不以您期望的方式展现。粒子陷进地里才停下、碰到天花板就消失不见是正常的情况（对程序运行而言）。

## horizontalRelativeCollisionDiffuse, verticalRelativeCollisionBounce

`horizontalRelativeCollisionDiffuse`决定碰撞时水平方向的扩散范围。

> 作为参考：基准值为1，指**最大**100%的动能都用于水平方向扩散。即这样会展现类似完全弹性碰撞的效果。

`verticalRelativeCollisionBounce`决定碰撞时垂直方向的扩散范围。

> 基准值为1，指**最大**以100%的法向速度反弹。即这样会展现类似完全弹性碰撞的效果。

> 请注意，此处的“水平”“垂直”是相对碰撞表面而言的。

## friction, afterCollisionFriction

`friction`决定粒子运动时速度逐渐减小的幅度。

`afterCollisionFriction`决定粒子碰撞之后的新摩擦力数值。如果你不需要在碰撞后改变摩擦力，填入与`friction`相同数值即可。

> 作为参考：玩家正常行走时的摩擦力系数是0.6，在冰上时是0.98。
>
> 请注意，摩擦力是指数作用于粒子速度的，即每tick有`vx = vx * friction`。
>
> 输入超过1的值是未定义行为。

## gravity, afterCollisionGravity

`gravity`决定粒子运动时所受重力大小。

`afterCollisionGravity`决定粒子碰撞之后的新摩擦力数值。如果你不需要在碰撞后改变重力，填入与`gravity`相同数值即可。

> 作为参考：为0.01的重力值就可以展现出缓缓下落的效果，0.02-0.03的重力值则更接近正常下落的效果，更高的值会展现出重物快速下落的效果（~~亚里士多德狂喜~~）。
>
> 与摩擦力不同的是，重力是线性地、以0.04倍作用于粒子的。

## xDeflection, zDeflection, xDeflectionAfterCollision, zDeflectionAfterCollision

`xDeflection, zDeflection`决定粒子运动时所受的偏转力。类似水平方向的重力，线性地起作用。

`xDeflectionAfterCollision, zDeflectionAfterCollision`决定碰撞后粒子运动所受的偏转力。

## rollSpeed

`rollSpeed`决定粒子的自转速度，像`lifeTime`一样有着随机上下10%误差

> `rollSpeed`不为0时将使粒子在生成时带有随机的旋转角度。
>
> 如果你想要一个拥有随机初始旋转角度，但后续不旋转的粒子，你可以把这个值设定为一个很小的非零值。
>
> 作为参考：为1时代表每tick旋转360°

## interactWithEntity, horizontalInteractFactor, verticalInteractFactor

`interactWithEntity`决定粒子是否会在玩家路过时被带着飘起来。

`horizontalInteractFactor`决定被扰动时水平方向能够获得多少速度。基准值为1，指最大能够获得与玩家相同的水平速度。

`verticalInteractFactor`决定被扰动时垂直方向能够获得多少速度。计算时，取玩家垂直方向上的速度、水平方向速度的几何平均数的最大值，再乘以此值。

> 作为参考：[Extinguish](https://www.curseforge.com/minecraft/mc-mods/extinguish-by-uss_shenzhou)的干粉粒子扰动系数分别为0.3和0.12。
>
> 请注意，由于客户端和服务端的数据差异，由本客户端玩家产生的扰动效果往往和其他玩家产生的效果相比有强弱差异。

## renderType

决定粒子的渲染模式。

<font color=#228b22>如果你不熟悉时此项，建议选择`PARTICLE_SHEET_TRANSLUCENT`，这将允许粒子拥有半透明度。`PARTICLE_SHEET_OPAQUE`则将忽略粒子的半透明度。</font>

<font color=#dc143c>**在不了解的情况下，切勿选择`CUSTOM`。**</font>

> MP的renderType有一些特殊的改动，以允许更广的颜色设置范围（参考下文）。我们已经针对常见的渲染/优化模组作了改动，但仍然可能存在潜在的兼容性问题，如遇到问题请及时进行反馈。

## r, g, b

决定粒子的贴图会被作何种颜色变化。小于0的值等同于0，不设硬性上限。

> 作为参考：`(1,1,1)`表示按贴图本身的颜色来渲染。
>
> `(3,1,1)`表示将贴图的红色增加为原来的三倍，其余颜色分量保持不变。值得注意的是，通常情况下，最终变化结果会被限制在255之内。即`(123,123,123) × (3,1,0.4) = (255,123,49)` 。

## bloomFactor

决定粒子的泛光会被作何修正。

> 这是一个联动项，需要安装***[Shimmer](https://github.com/Low-Drag-MC/Shimmer)***才能起作用。值为0或1。0表示无泛光，1表示正常泛光。

<font color=#ff7f50>***Shimmer***与***Optifine不兼容***。</font>

<font color=#ff7f50>如果你安装了Iris或Oculus并打开光影，为保证兼容性，粒子渲染会自动降级处理。在开启光影前生成的粒子不会被渲染。</font>

<font color=#ff7f50>同时泛光也不生效，这意味着在任意平台开启光影时均无法启用泛光。</font>

<font color=#ff7f50>类似地，r，g，b的系数上限为1。填写超过1的值无效。这意味着您可能不能任意地对贴图颜色进行想要的变化。</font>

## beginAlpha, endAlpha, alphaMode

`beginAlpha`决定粒子生成时的不透明度。

`endAlpha`决定粒子消失时的不透明度。如果不需要不透明度变化，填入与`beginAlpha`相同值即可。范围均限定在0-1。

`alphaMode`决定粒子的不透明度如何变化。`linear`指线性变化，`index`指指数变化，`sin`指正弦变化。如果不需要不透明度变化，填入`linear`即可。

> 作为参考：1代表粒子完全不透明，0代表粒子完全透明。

> 假设`beginAlpha`为1，`endAlpha`为0.1（即一个逐渐变淡的粒子），粒子存活时间为100tick（5秒），则三种变化模式曲线模拟如图：
>
> ![image](https://user-images.githubusercontent.com/57312492/187078262-1a8b4737-b721-4df4-b092-2ca51bd0279d.png)

>
> 注意，为了更好地突出与其他方式的差异，指数变化时的底数规定为10。
>
> 正弦变化使用`sin`函数的`3/5`次方以突出与`linear`的差异，同时为简化运算，使用查表法和线性插值计算。

## beginScale, endScale, scaleMode

`beginScale`决定粒子生成时的缩放值。

`endScale`决定粒子消失时的缩放值。如果不需要粒子大小变化，填入与`beginScale`相同值即可。

`scaleMode`决定粒子的缩放如何变化。三种选项与上文alpha变化模式相同。

> 作为参考：1代表粒子按原样大小。更大的值将会使粒子变得更大。

> 假设`beginScale`为0.3，`endScale`为4.5（即一个不断变大的粒子），粒子存活时间为100tick（5秒），则三种变化模式曲线模拟如图：
>
> ![image](https://user-images.githubusercontent.com/57312492/187078284-8321bc4f-5250-49bd-b16b-443b840f02c4.png)



以下内容都是可选的，而非必填的。

## whoCanSee

> 感谢`@MalayP`的建议。

`whoCanSee`决定粒子数据会被发往哪些玩家。像原版指令一样，使用实体目标选择器。不填写时默认粒子被发往维度内的所有玩家。

## expireThen

> 感谢`@MalayP`的建议。

`expireThen`决定粒子消失时会变为其他什么粒子。前必须有指定的`whoCanSee`，后接一条完整的`madparticle`指令。这意味着一整条mp指令可以嵌套式地延伸，一个父粒子可以有一串子粒子。

> - 聊天窗口允许的最大字符长度为256，这意味着它不支持您使用嵌套过的指令；命令方块允许的最大长度为32500，您理论上可以嵌套约161条（即总共162条，按200字符/条计算）子粒子指令。但过于复杂的嵌套可能会导致巨大的网络包和过多的内存占用，以及其他可能的问题。
> - 与第一条`mp`指令生成父粒子稍有不同的是，在子粒子指令中，你可以在一些参数处填写等于号`=`（对于数值参数），或`INHERIT`（对于布尔（被枚举替代）和枚举），这表示子粒子的这个参数将会继承于其父粒子。
> - `=`和通常的`~`、`^`相似，但不同之处在于，`=`拥有简单的最高优先级，其存在将会覆盖这个参数下的所有其他数字。因此，不仅`=`能够表示“此参数继承于父粒子”，`=-1=`、`3=`、`==1==2==3==`也被接受并表示相同的含义。
> - 请不要在最父粒子的参数处使用`=`和`INHERIT`（即使没有被标记为红色），这可能会导致意外的行为。
> - 子粒子的`amount`参数将会被忽略，即保持为1。同时我们建议您也输入1，而不是其他值（尽管不会有其他问题）。
> - 父粒子的`whoCanSee`参数将会被忽略，以最后一个`whoCanSee`（即最子粒子）为准。
>
> ---
>
> - 以下参数，有`√`代表其可以被继承，可以使用`=`或`INHERIT`；`×`代表其不能被继承，您必须显式地写明值；`〇`代表其值将会被忽略。
>
> ```
> ... expireThen
> //基本信息
> × targetParticle (Particle) //要模仿的粒子
> √ spriteFrom (MadParticle.SpriteFrom) //贴图选择方式（随机|按时间变化）
> √ lifeTime (int) //持续时间
> √ alwaysRender (InheritableBoolean) //是否忽略最大粒子距离（默认为32格）
> 〇 amount (int) //单次生成数量
> //生成相关
> √ px, py, pz (double) //生成位置
> √〇 xDiffuse, yDiffuse, zDiffuse (double) //生成位置误差 <如果选择继承则忽略误差>
> √ vx, vy, vz (double) //生成速度
> √〇 vxDiffuse, vyDiffuse, vzDiffuse (double) //生成速度误差 <如果选择继承则忽略误差>
> //运动相关
> √ collision (InheritableBoolean) //是否与方块碰撞
> √ bounceTime (int) //最大碰撞次数
> √ horizontalRelativeCollisionDiffuse,verticalRelativeCollisionBounce (double) //碰撞时水平扩散/垂直反弹系数
> × friction, afterCollisionFriction (float) //阻力，碰撞后阻力 <有歧义而不允许继承>
> × gravity, afterCollisionGravity (float) //重力，碰撞后重力 <有歧义而不允许继承>
> × xDeflection, zDeflection, xDeflectionAfterCollision, zDeflectionAfterCollision (float) //x,z偏转力 <有歧义而不允许继承>
> √ rollSpeed (float) //自转速度 <如果选择继承则一并继承自转值>
> √ interactWithEntity (InheritableBoolean) //是否被玩家带动
> √ horizontalInteractFactor, verticalInteractFactor (double) //水平扰动系数，垂直扰动系数
> //显示相关
> × renderType (renderType) //渲染模式
> √ r, g, b (double > float) //颜色
> √ bloomFactor (float) //泛光强度
> × beginAlpha, endAlpha (float) //初始/结束不透明度 <有歧义而不允许继承>
> √ alphaMode (MadParticle.ChangeMode) //不透明度变化模式（线性|指数|正弦）
> × beginScale, endScale (float) //初始/结束缩放 <有歧义而不允许继承>
> √ scaleMode (MadParticle.ChangeMode) //缩放变化模式（线性|指数|正弦）
> //附加内容
> 〇 whoCanSee (entity) //能够看到此粒子的玩家
> expireThen ...

