## Bemcloud是什么?
一个内容管理后台系统，0代码开发后台。

## Bemcloud入门


### 先介绍下使用bemcloud需要的2个概念：
打开 “控制台/系统管理”，可以看见一系列菜单，我们先解释schema和菜单管理。

schema可以理解为后台数据库表结构，当需要存储一条新的结构或者新的用途的数据时需要创建一条新的schema。
schema也像C语言中的结构体，每新创建一个schema就是新定义一个struct。

菜单管理可以理解为为schema定义的表结构做出具体应用。
当我们用菜单管理选择了collection（新建的schema）来定义一个新的菜单， 就相当于为数据表结构做了创建，也相当于对应C语言中用结构体，去定义了一个结构体变量数组。
当我们用菜单的时候，可以增删改里边的数据。 这个操作就对应数据库表中的数据的增删改， 也相当于C语言对结构体变量数组的赋值。



# Bemcloud操作示例
## 我们先举一个最简单的例子。当我们要做一个app或者网站。
cilent端要显示两个信息

1)一个标题。

2)一个图片。

标题和图片需要后台管理员去更新维护。

## 后台需要操作步骤：

### 1. 进入Schema新建一个schema，
ID：bemCloudDemoSchemaID

集合：bemCloudDemoData

新建两条如图所示表项bemCloudDemoTitle+bemCloudDemoPic。

其他选项全默认。

其中标题选择的控件是input， 
图片的控件选择 upload-image-658*366.
![Aaron Swartz](http://bemcloud.b0.upaiyun.com/images/0707747878e50ac550c7364e562d35b3.png)

### 2. 进入菜单管理，新建一个菜单。
名称：bemCloudDemo数据

路径：bemCloudDemo

Collection：bemCloudDemoSchemaID

确定后，会看见控制台根目录下出现bemCloudDemo目录。
![Aaron Swartz](http://bemcloud.b0.upaiyun.com/images/22619adabd0cb03c3085e4ec7bf9a0c9.png)

### 3. 进入bemCloudDemo。可以看见表结构有我们在schema中输入的“标题”“图”两项
然后新建一条数据：

标题：bemCloudDemo标题

图：选择一个已有图片。

点击确定。

![Aaron Swartz](http://bemcloud.b0.upaiyun.com/images/95315d0e155b1d43c5e9633e71ca12d1.png)

此时我们后台已经基本创建完成。

看我们web网址位置，显示的是：

http://manage.bemcloud.com/app/_test/bemCloudDemoSchemaID

我们把manage换成api,app换成crud.

http://api.bemcloud.com/crud/_test/bemCloudDemoSchemaID

访问网址，得到如下结构。

{"code":1002,"message":"未登录"}艹，不好使！！！

这是因为我们后台没有跟数据的读权限进行授权。

### 4.现在我们为数据授权。
打开系统管理/角色管理， 点击所”有用户”的“授权”
 为 bemCloudDemoSchemaID 增加读权限。

点击确定，再次刷新
http://api.bemcloud.com/crud/_test/bemCloudDemoSchemaID 。

可以得到如下数据：

{"code":0,"t":1462676447313,"result":{"_test/bemCloudDemoSchemaID":[{"_id":"572e936478b2a14a485cbe2b","bemCloudDemoTitle":"bemCloudDemo标题","bemCloudDemoPic":"http://bemcloud.b0.upaiyun.com/images/81b2a5b7fccf5f59a9637612ef1603ca.jpg","create_time":1462670180837,"_owner":"0"}]},"ret":1,"page":1,"pagesize":999,"total":1}

此时对于client访问的需求已经满足。

### 5.创建后台管理员
此时我们后台数据的录入此时是开发人员操作的。真正后台运营时，需要运维人员去录入数据，
但是又不能给运维人员太大权限。

这时候就需要创建一个管理员，并为他授权。

我们先从角色管理中创建demoAdmin。授权对数据的读写权限。
![Aaron Swartz](http://bemcloud.b0.upaiyun.com/images/00da52c2795923b4d0e10a9e8a7600d7.png)
![Aaron Swartz](http://bemcloud.b0.upaiyun.com/images/252c76d367c2e0194e824ad76aba11a9.png)

然后从用户管理中创建admin并从备选区域拖拽“bemCloudDemo管理员” 进入已选区域。

输入昵称，密码等选项。
![Aaron Swartz](http://bemcloud.b0.upaiyun.com/images/8b8c7f81245f5b5327a0d12760172574.png)

再用我们新创建的admin用户登录控制台。

界面就变成如下所示：

![Aaron Swartz](http://bemcloud.b0.upaiyun.com/images/16731f525f7cf59079c0e3cfa98e9396.png)

我们的第一个简单例子完成了。

## 我们再举一个例子。以app爱鲜蜂为例子。
爱鲜蜂首页中，有焦点图，还有商品。

我们要根据焦点图和商品的需求创建后台。

需求分析：

1. 后台需要对焦点图，创建schema。

2. 需要对商品创建schema。

3. 需要对商品分类创建schema。

4. 首页数据我们希望一次HTTP请求就可以全部获取，所以需要一个新schema，包含了焦点图和商品。

#### 创建schema
我们先创建4个schema “axfFocus,axfGoods,axfCategory,axfHome”
![Aaron Swartz](http://bemcloud.b0.upaiyun.com/images/bd262e4deb45634ce2ca65477481c0a4.png)
#### 创建控件
当后台录入水果或者焦点图的时候读取的数据源是不同的，
这时候我们需要创建2个新的控件 “draggable-selector-fruit和draggable-selector-axfFocus”，
他们都有自己的数据源。

当创建控件时，集合输入的就是数据源。

![Aaron Swartz](http://bemcloud.b0.upaiyun.com/images/fca020ddde3bff49fc35465706596173.png)
![Aaron Swartz](http://bemcloud.b0.upaiyun.com/images/d3cc5635720f6bcf33130903a46f9ac4.png)
![Aaron Swartz](http://bemcloud.b0.upaiyun.com/images/8018f52dedd93b584e2d3d4533805a85.png)

#### 修改schema
我们再回到schema中去修改爱鲜蜂的4个schema中的具体参数。

控件选择我们刚刚创建的控件。
![Aaron Swartz](http://bemcloud.b0.upaiyun.com/images/f8580815249c949b367022ce0041a05d.png)
![Aaron Swartz](http://bemcloud.b0.upaiyun.com/images/41dba8bc83db9e6a058ce1f9968de796.png)
![Aaron Swartz](http://bemcloud.b0.upaiyun.com/images/6c884cc893606350f67b2a2266e05c3f.png)
![Aaron Swartz](http://bemcloud.b0.upaiyun.com/images/e25fc9d80bb577fa15dd0446b40f7fa5.png)

#### 创建菜单
创建爱鲜蜂菜单，菜单中创建4项，“首页数据，商品管理，分类管理，首页焦点图”
对象collection选择创建的爱鲜蜂schema。
![Aaron Swartz](http://bemcloud.b0.upaiyun.com/images/11223ca9f8069799aedcefe3f1b9f268.png)

#### 创建管理员
同第一个例子一样，为运维人员创建一个新账号，分配权限。

我们截图中是admin是给两个例子一个admin用户。

登录后效果见第一个例子。

此时后台任务全部完成，剩下将由管理员那录入数据。


#### client访问数据
此时用页面刷新api.bemcloud.com/crud/_test/axfHome 就可以看见首页数据了。
出来结果是：

{"code":0,"t":1461903332501,"result":{"_test/axfHome":[{"_id":"5722df9fc75431b93e60ace7","focus":["5722d7efc75431b93e60acc8"],"fruit":["5722ddf9c75431b93e60acd9"],"create_time":1461903263400,"_owner":"0"}]},"ret":1,"page":1,"pagesize":999,"total":1}

但是 _id对client没有， 这时候需要加请求参数?ext=embed把首页数据展开
api.bemcloud.com/crud/_test/axfHome?ext=embed

获取结果就是：

{"code":0,"t":1461903420022,"result":{"_test/axfHome":[{"_id":"5722df9fc75431b93e60ace7","focus":[{"_id":"5722d7efc75431b93e60acc8","url":"http://app.bemcloud.com/psg/cabinet","create_time":1461901295137,"_owner":"0"}],"fruit":[{"_id":"5722ddf9c75431b93e60acd9","name":"爱鲜蜂,进口山竹","category":{"_id":"5722ddbac75431b93e60acd7","name":"水果","create_time":1461902778648,"_owner":"0"},"detail":"300-400g 4粒","originPrice":65,"price":22.5,"create_time":1461902841439,"_owner":"0"}],"create_time":1461903263400,"_owner":"0"}]},"ret":1,"page":1,"pagesize":999,"total":1}

至此，前端可以自行开发后续工作。



## bemcloud控制台具体界面参数



### schema:
schema是整个bemcloud的基础， 用来定义数据库表结构。
现在bemcloud为用户提供近百个基础schema，用户也可以自定义新的schema。

ID: 给“菜单管理”的collection用，是schema的唯一标示

集合：在后端数据库中实际生成的表名。

其他选项：对于此schema的操作权限，支持批量导入导出csv格式。

字段：数据库中存储的字段名称，需要唯一。

名称：最后生成的管理菜单下，列表头内容。参考例子1的截图。“名称”是“标题”，“图”，都显示成一列。

控件：对应字段的后端控件。比如对应字段是上传图片，就选择上传图片相关控件。

如果是输入标题的功能，后端就选择input。参考后续控件详细介绍。

显示：生成菜单中对应列的显示结果。

值：  数据内容。比如文字或图片。

控件：带控件显示内容， 比如选择的是上传图片控件。这样就显示上传图片控件+图片，方便用户直接点击控件来修改。
  不显示： 就是不显示

编辑：
 必填：再生成菜单后，录入内容时，此项必填。
 可编辑：此项录入后可编辑。
 不可编辑：录入后不可编辑。

默认值：就是默认值

模板：模板勾选后，支持用jade模板的语法来实现自定义内容的展示。
这样就可以让显示页面更丰富。

每添加一个字段，最后的管理菜单就多一列。

例如：
schema中的versionControl:  支持新建，删除，编辑，批量删除 操作。
在 “系统管理/菜单管理” 目录下 创建 “版本控制”， collection中添加”versionControl”
就生成了 “系统管理/版本控制目录” 下的表， 它支持的就是 versionControl的所有操作。
显示名称是“正式版本”。
### 菜单管理

名称：就是新加菜单的名称

路径：路径以“/”为分隔符，在控制台下生成多级目录结构。

collection：数据来源，从已创建的schema中选取。用它点击菜单后就显示对应schema的表格。

url：可以站内或者站外的一个链接，用它后进入菜单显示的就是链接的地址界面。

这还得再琢磨琢磨，这个链接的描述和使用还得再解释解释。

### 控件管理

控件可以基于已有控件去创建指定数据源的新控件，但是不能创建没有基础控件的新控件。



名称：控件ID，用来给schema中选择控件时用。

基础控件：控件的基础控件，类似C++的继承。 比如upload-image-16:9控件的基础控件是upload.

参数：
  集合：数据源，选schema ID
  url：网络数据作为数据源。 bemcloud会用这个数据源返回数据作为数据。
  我们对这个url的返回值格式有要求。

下边还有一个空行，这个是控件的参数，具体用法要从控件文档中去看。

备注：就是备注

例如如 select-control 控件， 它就是 “控件管理”功能实现时用到的控件， 进入select-control，可以看见名称是“select-control”
基础控件是 “select” 也就是select-control是“select” 控件派生出来的。
参数的 “集合/url”  是选择控件应用的数据源， 比如select-control 使用的数据源，就是 所有控件， 所以从下边下来菜单中可以看见，它的数据源就是”_control”。 所以“控件管理”菜单显示出来的数据都是一个个控件。 _control 也就是一个Schema中的一个表项。
select-user 控件的数据源就是 “_user”。

### 角色管理
我们可以创建多个不同角色， 比如一个控制台创建了两个APP，作为两个app的server。两个APP由不同人员运维。

我们就需要创建两个角色，分别授予不同的数据访问权限。

再用这些角色去创建一个或多个用户，生成用户名交给运维人员。

id：唯一标识

名称：名称，藐视。

授权：对不同schema授权。给对应角色能操作的表进行相应增删改查的授权。

### 用户管理

登录ID：用户登录名

UID：自动生成

密码：密码

昵称：显示昵称

角色过滤框：根据输入过滤备选中数据。

已选：从备选中拖过来，就是我们从角色管理中创建的角色

备选：显示的是角色管理中已经创建的所有角色。

### cloud flow管理 (step)

用户可以用bemcloud提供的cloud flow，bemcloud也支持用户自定义代码上传。

用户上传的代码可以读写变量context，context由上一个step传下来，数据会传给下一个step.

id:唯一标识

名称：就是名称

代码：用户自定义代码。自己保证逻辑，bemcloud管不着。

### 定时发布

拥有定时发布功能，用户可以选择一些已有的step，定时去执行

### MS Hook

一些用户希望当一些API操作一些特定schema的时候，执行自定义的逻辑。
这时候就要用MS HOOK。 先定义好自定义的step，然后在hook里边选择上要执行的step。就可以了。

schema id:hook执行的触发chema

hook name:名字

步骤：

已选：出发hook的时候执行的step，从备选中拖拽过来。

备选：显示的是已经定义的所有step。

# 控件详细介绍

### checkbox
复选框

不支持限制参数

    
### textarea
多行文本输入控件。

不支持限制参数

### editor	
富文本编辑器

不支持限制参数


### upload
上传控件

限制参数：

sp:Upyun,Jinshan， 选择存储位置

ak:

dir:存储目录结构

bucket:金山的概念，给分的空间

accept: 上传类型，图片之类的，需要是选择我们提供的

minWidth:图片的话，有用

minHeight:图片的话，有用


### input
单行文本输入控件。

限制参数：

type: password,number

maxLength:最大长度

readonly:是否只读



### select
表单控件 ，可用于在表单中接受用户输入。

限制参数：

valueField:存储值

ajax: 没输入的时候啥都不显示

params: {}

displayField: 显示值

allowEmpty: 是否允许是空

### label
它是不可见的。 我咋和用户说？？？

### checkbox-group	
多选控件

限制参数：

displayField:

valueField:


### date-picker			
日期选择控件

限制参数：

range: 选择时间范围

time: 可以选择时间


### auto-complete			
自动补齐控件

限制参数：

displayField: name?



### city-selector			
城市选择控件

不支持限制参数。

### code-editor
代码编辑控件

不支持限制参数


### switch	
开关控件

不支持限制参数


### draggable-selector
拖拽选择控件

限制参数：

params:

valueField:

context:

displayFields:


### map-suggest	
地点推荐控件

不支持限制参数


### tags-input
输入标签控件。

不支持限制参数



### CtrlCron
定时任务控件

不支持限制参数

### Radio   
单选框

限制参数：

defaultChecked: 默认是否勾选


* [mou](http://mouapp.com/)
* [ace](http://ace.ajax.org/)
* [jquery](http://jquery.com)

##关于作者

```javascript
  var ihubo = {
    nickName  : "草依山",
    site : "http://jser.me"
  }

