<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [0 修改记录](#0)
- [1 概述](#1)
- [2 接口约定](#2)
  - [2.1 统一响应模型](#2-1)
  - [2.2 分页请求](#2-2)
  - [2.3 分页响应](#2-3)
  - [2.4 请求地址](#2-4)
- [3 数据模型](#3)
  - [3.0 枚举](#3-0)
  - [3.1 优惠](#3-1)
  - [3.2 爆料](#3-2)
  - [3.3 SNS](#3-3)
  - [3.4 分类与商家](#3-4)
  - [3.5 价格](#3-5) 
- [4 接口定义](#4)
  - [4.1 爆料](#4-1)
  - [4.2 评论](#4-2)
  - [4.3 收藏](#4-3)
  - [4.4 赞/踩](#4-4)
  - [4.5 优惠](#4-5)
  - [4.6 价格](#4-6)
  - [4.7 个人中心](#4-7)
  - [4.8 其他](#4-8) 
- [5 其它](#5)
  - [5.1 接口需求权限列表](#5-1)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# 0 修改记录
|更新时间|变更内容|备注|
|:-:|:-:|:-:|
|2015-05-18|重新整合移动端接口文档，并引入版本说明||

# 1 概述

本文档是针对百度惠后端与移动端接口的说明文档，包括接口约定、数据模型和接口定义等。

# 2 接口约定

## 2.1 统一响应模型

名称：response

pageResponse见[分页响应](#1-3)
```
{
  "status": 0, // 0代表成功，其他状态码后续结合具体业务再定
  "msg": "", // 状态详情
  "data": { // 具体数据，可以为空
  	"result": {
  		// 数据结构与具体业务相关，参考下面[数据模型]定义
  	},
  	"page": pageResponse // 不分页时无此字段
  } 
}
```

## 2.2 分页请求

名称：pageRequest
```
{
  "pageNo": 1, // 必填，从1开始
  "pageSize": 20, // 必填
  "order": "asc", 
  "orderBy": "updateTime"
}
```
## 2.3 分页响应

名称：pageResponse
```
{
  "pageNo": 1, // 必有
  "pageSize": 20, // 必有
  "order": "asc",
  "orderBy": "updateTime",
  "totalCount":100 // 必有
}
```

## 2.4 请求地址

本节描述请求的URL结构。    
很多业务请求与PC端相同，即复用PC端接口，URL结构形如：
```
{系统域名}/facade/{业务类型}/{操作} 
```
对于只针对移动端的接口，在{业务类型}后添加/app以示分别，URL结构形如：
```
{系统域名}/facade/{业务类型}/app/{操作}
```
- 1. 业务类型可以是多级的，如/hui/like表示优惠点赞
- 2. 操作由一个动作构成，如增加、删除、更新、列表查询等     
示例如下：  
- 1. 优惠检索：/facade/hui/se/app/list
- 2. 优惠详情：/facade/hui/detail/app/get 

注：系统域名后续确定，前后端交互时使用HTTP协议，POST提交方式，数据结构为JSON, 编码为UTF-8。（非原生HTTP Restful方式）

# 3 数据模型

为方便描述，下面定义各业务涉及的数据模型，接口描述中涉及到数据模型时用${模型名}来指代。

## 3.0 枚举

|枚举名|枚举值|说明|
|:-:|:-:|:-:|
|targetType|1. 优惠 2. 商品 3. 评论|目标类型，适用于如评论、收藏等通用接口的入参|

## 3.1 优惠

### 3.1.1 列表页优惠

模型名：HuiForSearchList  
应用场景：首页优惠列表、优惠搜索结果列表、优惠过滤结果列表。  
JSON结构如下：  

```
{
  "id": 123,
  "title": "唐狮男装 秋装新款拼接格子领休闲T恤-113311025106 韩版学院风休闲百搭",
  "subTitle": "15.99美元(约￥150)",
  "price": "780.00", //价格
  "revealTime": "2015-03-08 12:12:12",
  "revealerName": "小明", //爆料用户昵称
  "categoryID: 123, //类目id
  "categoryName": "衣服鞋帽", //类目名称
  "merchantID": 123, //商家id
  "merchantName": "京东商城", //商家名称
  "itemType":1, //1单品，2活动
  "url": "http://www.jd.com/xxx?id=yyy", // 商品地址
  "smallSizeImageForListUrls":"[{"type":"size_190_190","url":"http://bs.baidu.com/weigou-prodb-image/6631f414cda7257f13bdf99e7b8ecfce_190x190.jpg"}]", // 小图图片地址
  "recommendReasonWithPureText": "推荐理由", 
  "likeNum": 65, // 赞数
  "unlikeNum": 65, // 踩数
  "likeStatus": 1,  // 当前用户的赞/踩状态：1: 点赞, -1: 踩, 0: 无
  "favorNum": 50, // 收藏数
  "favorStatus": 1, // 当前用户的收藏状态：0: 没有收藏， 1: 收藏,
  "favorTime": "2015-01-01 11:11:11", // 收藏时间
  "commentNum": 65, // 评论数
  "stamperStatus": 1 // 图章状态：0正常，1售罄，2过期，3热门
}
```
  
### 3.1.2 详情页优惠

模型名：HuiForDetail  
应用场景：优惠详情页  
JSON结构如下：  

```
{
  "id": 123,
  "title": "唐狮男装 秋装新款拼接格子领休闲T恤-113311025106 韩版学院风休闲百搭",
  "subTitle": "15.99美元(约￥  150)",
  "price": "780.00",
  "revealTime": "2015-03-08 12:12:12",
  "revealerName": "小明", //爆料用户昵称
  "categoryID: "123", //类目id
  "categoryName": "衣服鞋帽", //类目名称
  "merchantID": "123", //商家id
  "merchantName": "京东商城", //商家名称
  "itemType":1, //1单品，2活动
  "url": "http://www.jd.com/xxx?id=yyy", // 商品地址
  "largeSizeImageForDetailUrls": "[{"type":"size_300_300","url":"http://bs.baidu.com/weigou-prodb-image/6631f414cda7257f13bdf99e7b8ecfce_300x300.jpg"},{"type":"size_150_150","url":"http://bs.baidu.com/weigou-prodb-image/6631f414cda7257f13bdf99e7b8ecfce_150x150.jpg"},{"type":"size_700_x","url":"http://bs.baidu.com/weigou-prodb-image/6631f414cda7257f13bdf99e7b8ecfce.jpg"},{"type":"size_350_x","url":"http://bs.baidu.com/weigou-prodb-image/6631f414cda7257f13bdf99e7b8ecfce_350x0.jpg"}]” 
  "recommendReasonWithRichText": "<html><p>推荐理由</p></html>", // 富文本，html格式
  "likeNum": 65, // 赞数
  "unlikeNum": 65, // 踩数
  "likeStatus": 1,  // 当前用户的赞/踩状态：1: 点赞, -1: 踩, 0: 无
  "favorNum": 50, // 收藏数
  "favorStatus": 1, // 当前用户的收藏状态：0: 没有收藏， 1: 收藏,
  "favorTime": "2015-01-01 11:11:11", // 收藏时间
  "commentNum": 65, // 评论数
  "stamperStatus": 0 // 图章状态：0正常，1售罄，2过期，3热门
}
``` 

### 3.1.3 榜单优惠
模型名：HuiForHotRank  
应用场景：页面右侧热门榜单  
JSON结构如下：  

```
{
  "id": 123,
  "title": "唐狮男装 秋装新款拼接格子领休闲T恤-113311025106 韩版学院风休闲百搭",
  "subTitle": "15.99美元(约￥  150)",
  "imageUrl": "http://image.baidu.com/xxx", // 图片地址
  "likeNum": 65, // 赞数
  "commentNum": 65 // 评论数
}
```   

## 3.1.4 推荐优惠
模型名：HuiForRecommend  
应用场景：优惠个性化推荐  
JSON结构如下：  

```
{
  "id": 123,
  "title": "TODAY高级保湿霜买一赠一",
  "subTitle": "15.99美元(约￥  150)",
  "imageUrl": "http://image.baidu.com/xxx", // 图片地址
  "price": "58000"
}
```  

## 3.2 爆料

### 3.2.1 爆料抓取
模型名：TipOffItemCrawl
应用场景：发布爆料页面抓取第三方商品数据
JSON结构如下：

```
{
  "outerId":"jdh673nfkr", //商家优惠id，
  "price": "780.00",
    "merchantName": "苏宁电器",
  "itemType":1, //1单品，2活动
    "title": "唐狮男装 秋装新款拼接格子领休闲T恤-113311025106 韩版学院风休闲百搭", 
  "url": "http://www.jd.com/xxx?id=yyy", // 商品地址
  "imageUrl": ["http://image.jd.com/123.jpg","http://image.jd.com/124.jpg"] // 图片地址
}
```


### 3.2.2 爆料添加
模型名：TipOffItemAdd
应用场景：发布爆料页面
JSON结构如下：  

```
{
  "price": "780.00", //必填
  "merchantName": "苏宁电器", //必填
  "title": "唐狮男装 秋装新款拼接格子领休闲T恤-113311025106 韩版学院风休闲百搭", //必填
  "url": "http://www.jd.com/xxx?id=yyy", // 必填，商品地址
  "recommendReason": "推荐理由", // 必填
  "categoryId": "123", //必填类目id
  "subTitle": "15.99美元(约￥  150)", //选填
  "outerId":"jdh673nfkr",//选填，商家优惠id
  "imageUrl": ["http://image.jd.com/123.jpg","http://image.jd.com/124.jpg"], // 选填，图片地址
  "coverImageUrl": 1 // 封面图片索引，从0开始
}
```  

### 3.2.3 爆料修改
模型名：TipOffItemUpdate
应用场景：修改爆料的提交页面
JSON结构如下：  

```
{
  "tipoffId": 123, // 爆料id
  "price": "780.00", //必填
  "merchantName": "苏宁电器", //必填
  "title": "唐狮男装 秋装新款拼接格子领休闲T恤-113311025106 韩版学院风休闲百搭", //必填
  "url": "http://www.jd.com/xxx?id=yyy", // 必填，商品地址
  "recommendReason": "推荐理由", // 必填
  "categoryId": "123", //必填类目id
  "subTitle": "15.99美元(约￥  150)", //选填
  "outerId":"jdh673nfkr",//选填，商家优惠id
  "imageUrl": ["http://image.jd.com/123.jpg","http://image.jd.com/124.jpg"], // 选填，图片地址
  "coverImageUrl": 1 // 封面图片索引，从0开始
}
```  

### 3.2.4 爆料查看
模型名：TipOffItemView
应用场景：爆料查看页面
JSON结构如下：  

```
{
  "tipoffId": 123, // 爆料id
  "outerId":"jdh673nfkr",//商家优惠id，
  "price": "780.00",
  "merchantName": "苏宁电器",
  "itemType":1, 
  "title": "唐狮男装 秋装新款拼接格子领休闲T恤-113311025106 韩版学院风休闲百搭",
  "subTitle": "15.99美元(约￥  150)",
  "url": "http://www.jd.com/xxx?id=yyy",
  "imageUrl": ["http://image.jd.com/123.jpg","http://image.jd.com/124.jpg"],
  "coverImageUrl": 0 // 封面图片索引，从0开始
  "recommendReason": "推荐理由",
  "categoryId": "123"
}
```  

## 3.3 社交

### 3.3.1 评论
模型名：CommentItem
应用场景：优惠详情页下方获取评论内容 
JSON结构如下：  

```
{
  "id": 123, // 评论id
  "userName":"评论用户", // 评论用户名
  "userIcon":"http://image.baidu.com/1.jpg"
  "userIp": "评论用户ip", // 评论用户ip
  "targetType": 1, // 评论目标类型
  "targetId": 123, // 评论目标id
  "layer": 1, // 评论楼层
  "level": 1, // 评论星级
  "parentId": 0, // 评论父id
  "content": "评论内容", // 评论内容
  "ctime": "2015-02-03 16:37:00", // 评论创建时间
  "likeNum": 50, // 赞数
  "unlikeNum": 10, // 踩数
  "likeStatus": 1 // 点赞状态：1: 点赞, -1: 踩, 0: 无
}
```  

## 3.4 分类与商家

### 3.4.1 分类与商家
模型名：CategoryAndMerchant  
应用场景：首页显示商品分类、商家导航  
JSON结构如下：  

```
{
    "categoryTree": {
        "categoryId": 0, //根节点
        "categoryName": "",
        "logoUrl": "",
        "parentId": 0,
        "isLeaf": 0, //是否叶子节点
        "children": [
            {
                "categoryId": 1000000,
                "categoryName": "图书音像",
                "logoUrl": "http://bcs.baidu.com/xxx.png",
                "parentId": 0,
                "isLeaf": 0,
                "children": []
            },
            {
                "categoryId": 1000001,
                "categoryName": "家用电器",
                "logoUrl": "http://bcs.baidu.com/xxx.png",
                "parentId": 0,
                "isLeaf": 0,
                "children": []
            },
            {
                "categoryId": 1000012,
                "categoryName": "促销活动",
                "logoUrl": "http://bcs.baidu.com/xxx.png",
                "parentId": 0,
                "isLeaf": 1,
                "children": []
            }
        ]
    },
    "merchants": [
        {
            "merchantID": 1,
            "merchantName": "京东",
			"logo": "http://image.baidu.com/124.jpg" 
			
        },
        {
            "merchantID": 2,
            "merchantName": "苏宁电器",
			"logo": "http://image.baidu.com/124.jpg" 
        },
        {
            "merchantID": 3,
            "merchantName": "亚马逊",
			"logo": "http://image.baidu.com/124.jpg" 
        }
    ]
}
```  

## 3.5 价格

### 3.5.1 优惠详情页价格
模型名：PriceForHuiDetail  
应用场景：优惠详情页面展示对应商品的当前价格、历史价格、同类平台价格等信息  
JSON结构如下：  

```
{
  "id": 123,
  "skuId":456,
  "price": "780.00",
  "merchantName": "苏宁电器"
  "historyPrice": [ //该对象可能空（没有历史价格）
    {"2015-01-01": "1000.00"},
    {"2015-02-01": "800.00"},
    {"2015-03-01": "780.00"}
  ],
  "otherMerchantPrice": [ //该对象可能空（没有spu信息）
    {
      "skuId": 1,
      "price": "1000.00",
      "merchantId": 1,
      "merchantName": "京东商城",
      "skuUrl": "http://www.jd.com/xxx"
    },
    {
      "skuId": 2,
      "price": "1000.00",
      "merchantId": 2,
      "merchantName": "亚马逊",
      "skuUrl": "http://www.amazon.cn/xxx"
    },
  {
      "skuId": 3,
      "price": "1000.00",
      "merchantId": 3,
      "merchantName": "苏宁电器",
      "skuUrl": "http://www.suning.com/xxx"
    }
  ]
}
```  

### 3.5.2 比价详情页商品信息
模型名：SkuDetail  
应用场景：比价详情页面展示商品信息、商品收藏页
JSON结构如下：  

```
{
  "skuId": 123,
  "title": "唐狮男装 秋装新款拼接格子领休闲T恤-113311025106 韩版学院风休闲百搭",
  "price": "780.00",
  "merchantId": "123", //商家id
  "merchantName": "京东商城", //商家名称
  "url": "http://www.jd.com/xxx?id=yyy", // 商品地址
  "imageUrl": "http://image.baidu.com/xxx", // 图片地址
  "favorNum": 50, // 收藏数
  "favorStatus": 1, // 当前用户的收藏状态：0: 没有收藏， 1: 收藏,
  "favorTime": "2015-01-01 11:11:11" // 收藏时间，可为空
}
``` 

### 3.5.3 比价详情页价格及优惠信息
模型名：SkuPriceDetail  
应用场景：比价详情页面展示对应商品的历史价格、同类平台价格、相关优惠等信息  
JSON结构如下：  

```
{
  "skuId":456,
  "imageUrl": "http://image.baidu.com/xxx",
  "skuTitle": "霸王洗发水",
  "historyPrice": [ //该对象可能空（没有历史价格）
    {"2015-01-01": "1000.00"},
    {"2015-02-01": "800.00"},
    {"2015-03-01": "780.00"}
  ],
  "merchantPrice": [ //该对象可能空（没有spu信息时）
    {
      "skuId": 1,
      "price": "1000.00",
      "merchantId": 1,
      "merchantName": "京东商城",
      "merchantLogoUrl": "http://bcs.baidu.com/xxx",
      "skuUrl": "http://www.jd.com/xxx",
      "historyPrice": [ //该对象可能空（没有历史价格）
      {"2015-01-01": "1000.00"},
      {"2015-02-01": "800.00"},
      {"2015-03-01": "780.00"}
    ]
    },
    {
      "skuId": 2,
      "price": "1000.00",
      "merchantId": 2,
      "merchantName": "亚马逊",
      "merchantLogoUrl": "http://bcs.baidu.com/xxx",
      "skuUrl": "http://www.amazon.cn/xxx",
      "historyPrice": [ //该对象可能空（没有历史价格）
      {"2015-01-01": "1000.00"},
      {"2015-02-01": "800.00"},
      {"2015-03-01": "780.00"}
    ]
    },
  {
      "skuId": 3,
      "price": "1000.00",
      "merchantId": 3,
      "merchantName": "苏宁电器",
      "merchantLogoUrl": "http://bcs.baidu.com/xxx",
      "skuUrl": "http://www.suning.com/xxx",
      "historyPrice": [ //该对象可能空（没有历史价格）
      {"2015-01-01": "1000.00"},
      {"2015-02-01": "800.00"},
      {"2015-03-01": "780.00"}
    ]
    }
  ],
  "relatedItem": [
      ${HuiForSearchList}, ${HuiForSearchList}, ..., ${HuiForSearchList}
    ]
}
```  
    
# 4 业务接口

## 4.1 爆料

### 4.1.1 爆料抓取 

从第三方商城抓取商品相关信息，如价格、标题、图片等

#### 请求路径  
```
/facade/hui/tipoff/crawl
```
#### 请求参数  
```
{
  "url":"http://jd.com/123.html"
}
```  
#### 响应结果  
[TipOffItemCrawl定义](#2-2-1)
```
{
  "status": 0,
  "msg": "msg",
  "data": {
      "result":${TipOffItemCrawl}
  }
}
```  


### 4.1.2 添加爆料 

#### 请求路径  
```
/facade/hui/tipoff/add
```
#### 请求参数  
[爆料添加模型](#2-2-2)

#### 响应结果  
[统一响应模型](#1-1)

### 4.1.3 修改爆料 

#### 请求路径  
```
/facade/hui/tipoff/update
```
#### 请求参数  
[爆料修改模型](#2-2-3)

#### 响应结果  
[统一响应模型](#1-1)

### 4.1.4 查看爆料 

#### 请求路径  
```
/facade/hui/tipoff/get
```
#### 请求参数  
```
{
  "tipoffId": 123
}
```

#### 响应结果  
[TipoffItemView](#2-2-4)
```
{
  "status": 0,
  "msg": "msg",
  "data": {
    "result": ${TipoffItemView}
  }
}
```

### 4.1.5 删除爆料 

#### 请求路径  
```
/facade/hui/tipoff/delete
```
#### 请求参数  
```
{
  "tipoffId": 123
}
```

#### 响应结果  
[统一响应模型](#1-1)

## 4.2 评论

### 4.2.1 添加评论

#### 请求路径  
```
/facade/comment/add
```

#### 请求参数  

```
{
  "targetType": 1, // 评论目标类型
  "targetId": 123, // 评论目标Id
  "content": "我觉得很有道理", // 评论内容
  "level": 1 // 星级, 默认1，取值范围1-5(int)
}
```

#### 响应结果
```
{
  "status": 0,
  "msg": "msg",
  "data": {
    "result": 100 // 新增的评论id
  }
}
```

### 4.2.2 删除评论

#### 请求路径  
```
/facade/comment/delete
```

#### 请求参数  

```
{
  "commentId": 100 // 评论id
}
```

#### 响应结果
[统一响应模型](#1-1)

### 4.2.3 获取指定评论

#### 请求路径  
```
/facade/comment/get
```
#### 请求参数  
```
{
  "commentId": 10 //评论id
}
```

#### 响应结果
[CommentItem定义](#2-3-1)
```
{
  "status": 0,
  "msg": "msg",
  "data": {
    "result":${CommentItem}
  }
}
```

### 4.2.4 分页查询评论

#### 请求路径  
```
/facade/comment/page
```

#### 请求参数  
```
{
  "targetType": 1,
  "targetId": 123,
  "page": {
    "pageNo": 1,
    "pageSize": 20
  }
}
```

#### 响应结果
[pageResponse](#1-3)  
[CommentItem](#2-3-1)
```
{
  "status": 0,
  "msg": "msg",
  "data": {
    "page": pageResponse,
    "result": {
      "targetType": 1,
      "targetId": 123,
      "comments": [${CommentItem},${CommentItem},${CommentItem}]
    }
  }
}
```

## 4.3 收藏

### 4.3.1 增加/取消优惠收藏
#### 请求路径  
```
/facade/store/operate
```

#### 请求参数  
```
{
  "targetType": 1,
  "targetId": 123, // 目标Id，根据targetType的不同，如优惠Id、商品Id
  "status": 1 // 1: 收藏, 0: 取消收藏
}
```

#### 响应结果
[统一响应模型](#1-1)

### 4.3.2 分页查看优惠收藏
#### 请求路径  
```
/facade/store/page
```

#### 请求参数  
```
{
  "targetType": 1, // 优惠
  "page": {
    "pageNo": 1,
    "pageSize": 20
  }
}
```

#### 响应结果
[HuiForSearchList](#2-1-1)  

```
{
  "status": 0,
  "msg": "msg",
  "data": {
    "page": {
      "pageNo": 1,
      "pageSize": 20,
      "totalCount": 100
    },
    "result": [
      ${HuiForSearchList}, ${HuiForSearchList}
    ]
  }
}
```

### 4.3.3 查看优惠收藏信息

#### 请求路径  
```
/facade/store/find
```

#### 请求参数  
```
{
  "targetType": 1, // 优惠
  "targetIds":[111,123,135]
}
```

#### 响应结果
```
{
  "status": 0,
  "msg": "msg",
  "data": {
    "result": [
      {
        "targetId": 111, // 优惠Id
        "status": 0, // 0: 没收藏, 1: 收藏
        "count": 15 // 收藏数
      },
      {
        "targetId": 123,
        "status": 1,
        "count": 10
      },
      {
        "targetId": 135,
        "status": 1,
        "count": 55
      }
    ]
  }
}
```

### 4.3.4 分页查看商品收藏
#### 请求路径  
```
/facade/store/page
```

#### 请求参数  
```
{
  "targetType": 2, // 商品
  "page": {
    "pageNo": 1,
    "pageSize": 20
  }
}
```

#### 响应结果
[SkuDetail](#2-5-2)
```
{
  "status": 0,
  "msg": "msg",
  "data": {
    "page": {
      "pageNo": 1,
      "pageSize": 20,
      "totalCount": 100
    },
    "result": [
      ${SkuDetail}, ${SkuDetail}
    ]
  }
}
```

### 4.3.5 查看商品收藏信息

#### 请求路径  
```
/facade/store/find
```

#### 请求参数  
```
{
  "targetType": 2, // 商品
  "targetIds":[111,123,135]
}
```

#### 响应结果
```
{
  "status": 0,
  "msg": "msg",
  "data": {
    "result": [
      {
        "targetId": 111, // 商品Id
        "status": 0, // 0: 没收藏, 1: 收藏
        "count": 15 // 收藏数
      },
      {
        "targetId": 123,
        "status": 1,
        "count": 10
      },
      {
        "targetId": 135,
        "status": 1,
        "count": 55
      }
    ]
  }
}
```

## 4.4 赞/踩

### 4.4.1 增加/取消点赞
#### 请求路径  
```
/facade/like/operate
```

#### 请求参数  
```
{
  "targetType": 1, // 对象类型
  "targetId": 123, // 对象Id
  "status": 1, // 1:赞, -1: 踩, 0:取消
}
```

#### 响应结果
[统一响应模型](#1-1)

### 4.4.2 查看点赞信息
#### 请求路径  
```
/facade/like/find
```

#### 请求参数  
```
{
  "targetType": 1,
  "targetIds": [123, 111]
}
```

#### 响应结果
```
{
  "status": 0,
  "msg": "msg",
  "data": {
    "result": [
      {
        "targetType": 1,
        "targetId": 123,
        "status": 1, // 1: 点赞, -1: 踩, 0: 无
        "likeNum": 113, // 赞数
        "unlikeNum": 1 // 踩数
      },
      {
        "targetType": 1,
        "targetId": 111,
        "status": -1,
        "likeNum": 10,
        "unlikeNum": 0
      }
    ]
  }
}
```

## 4.5 优惠

### 4.5.1 优惠列表
业务上有搜索、按照商户/分类过滤等查询方式，接口上我们认为是同一个，只是参数传入不同。

#### 请求路径
```
/facade/hui/se/app/list  
```
#### 请求参数
```
{
  "condition": {
    "keyword": "手机", // 搜索关键词，可为空
    "categoryIDs": [1,2,3], // 优惠分类ID列表，可为空
    "merchantIDs": [4,5,6] // 商家ID列表，可为空
  },
  "page": ${pageRequest}
}
```

#### 响应结果
```
{
  "status": 0,
  "msg": "",
  "data": {
    "page": ${pageResponse},
    "result": [
      ${HuiForSearchList}, ${HuiForSearchList}, ..., ${HuiForSearchList}
    ]
  }
}
```

### 4.5.2 热门榜单  
#### 请求路径  
```
/facade/hui/hotrank/list  
```
#### 请求参数  
```
{
  "size": "8" //最大50
}
```  
#### 响应结果  
```
{
  "status": 0,
  "msg": "",
  "data": {
    "result": [
      ${HuiForHotRank}, ${HuiForHotRank}, ..., ${HuiForHotRank}
    ]
  }
}
```  

### 4.5.3 优惠详情

#### 请求路径
```
/facade/hui/detail/app/get  
```

#### 请求参数
```
{
  "id": 123
}
```

#### 响应结果
```
{
  "status": 0,
  "msg": "",
  "data": {
    "result": ${HuiForDetail}
  }
}
```  

### 4.5.4 优惠推荐  
#### 请求路径  
```
/facade/hui/recommend/list  
```
#### 请求参数  
```
{
  "size": 12 //最大50
}
```  
#### 响应结果  
```
{
  "status": 0,
  "msg": "",
  "data": {
    "result": [
     ${HuiForRecommend}, ${HuiForRecommend}, ${HuiForRecommend}        
    ]
  }
}
```  

## 4.6 价格

### 4.6.1 优惠详细价格信息  
#### 请求路径  
```
/facade/hui/detail/price/get  
```
#### 请求参数  
```
{
  "id": 123 //优惠id
}
```  
#### 响应结果  
```
{
  "status": 0,
  "msg": "",
  "data": {
    "result": ${PriceForHuiDetail} //可能空
  }
}
```

### 4.6.2 比价详情商品信息 
#### 请求路径  
```
/facade/hui/sku/detail/get
```
#### 请求参数  
```
{
  "url":"http://jd.com/123.html"
}
```  
#### 响应结果  
```
{
  "status": 0,
  "msg": "error msg",
  "data": {
    "result": ${SkuDetail}
  }
}
```  

### 4.6.3 比价详情及相关优惠 
#### 请求路径  
```
/facade/hui/sku/price/get  
```
#### 请求参数  
```
{
  "skuId": 123 //商品id
}
```  
#### 响应结果  
```
{
  "status": 0,
  "msg": "",
  "data": {
    "result": ${SkuPriceDetail}
  }
}
```

## 4.7 个人中心

### 4.7.1 我的收藏
收藏包括商品、优惠，发现暂时不做  
[优惠收藏](#3-3-2)  
[商品收藏](#3-3-4)


### 4.7.2 我的爆料

#### 请求路径  
```
/facade/my/tipoff/page
```

#### 请求参数  
```
{
  "pageNo": 1,
  "pageSize": 20
}
```

#### 响应结果
[pageResponse](#1-3)  

```
{
  "status": 0,
  "msg": "",
  "data": {
    "result": [
        {
          "tipoffId": 123,
          "title": "兰蔻xxx 150ml",
          "subTitle": "￥129包邮",
          "status": 5, //5已发布、4待发布、3审核拒绝、2废弃、1审核中、0待审核
          "statusUpdateTime": "2015-01-01 12:00:00", 
                    // 爆料状态最近一次修改时间
          "content": "兰蔻小黑瓶xxxxxxxxx", // 内容（纯文本），即推荐理由
          "rejectReason": "yyy" // 拒绝理由
        },
        {
          "tipoffId": 123,
          "title": "兰蔻xxx 150ml",
          "subTitle": "￥129包邮",
          "status": 4, // 5已发布、4待发布、3审核拒绝、2废弃、1审核中、0待审核
          "statusUpdateTime": "2015-01-01 12:00:00", 
                    // 爆料状态最近一次修改时间
          "content": "兰蔻小黑瓶xxxxxxxxx", // 内容（纯文本），即推荐理由
          "rejectReason": "yyy" // 拒绝理由
        }
      ]
    "page": ${pageResponse}
  }
}
```

### 4.7.3 登录信息查询

#### 请求路径  
```
/facade/my/login/get
```

#### 请求参数  
无

#### 响应结果
```
{
  "status": 0,
  "msg": "msg",
  "data": {
    "result": {
      "isLogin": 1, // 1表示登录，0表示未登录
    "passportId": 1,
    "passportName": "李彦宏",
    "passportDisplayName": "Robin",
    "sex": 1, // 1：男，2：女，3：未知
    "headImageUrl": "bcs.baidu.com/xxx", // 头像图片url
    "email": "liyanhong@baidu.com", // 邮箱地址
    "mobileNo": "130xxxxxxxx" // 手机号
  }
  }
}
```

## 4.8 其它

### 4.8.1 商品分类与商家导航

#### 请求路径  
```
/facade/hui/categoryAndMerchant/app/get  
```
#### 请求参数  
```
空
```  
#### 响应结果  
```
{
  "status": 0,
  "msg": "",
  "data": {
    "result": ${CategoryAndMerchant}
  }
}
```

# 5 其它  

## 5.1 接口需求权限列表  

|接口名|使用对象|读权限|写权限|登录权限|
|:-:|:-:|:-:|:-:|:-:|
|爆料抓取|前端 & 移动端|是|是|是|
|添加爆料|前端 & 移动端|是|是|是|
|修改爆料|前端 & 移动端|是|是|是|
|查看爆料|前端 & 移动端|是|否|否|
|删除爆料|前端 & 移动端|是|是|是|
|添加评论|前端 & 移动端|是|是|是|
|删除评论|前端 & 移动端|是|是|是|
|获取指定评论|前端 & 移动端|是|否|否|
|分页查询评论|前端 & 移动端|是|否|否|
|增加/取消优惠收藏|前端 & 移动端|是|是|是|
|分页查看优惠收藏|前端 & 移动端|是|否|是|
|查看优惠收藏信息|前端 & 移动端|是|否|是|
|分页查看商品收藏|前端 & 移动端|是|否|是|
|查看商品收藏信息|前端 & 移动端|是|否|是|
|增加/取消点赞|前端 & 移动端|是|是|是|
|查看点赞信息|前端 & 移动端|是|否|否|
|优惠列表|前端 & 移动端|是|否|否|
|热门榜单|前端 & 移动端|是|否|否|
|优惠详情|前端 & 移动端|是|否|否|
|优惠推荐|前端 & 移动端|是|否|否|
|优惠详细价格信息|前端 & 移动端|是|否|否|
|比价详情商品信息|前端 & 移动端|是|否|否|
|比价详情及相关优惠|前端 & 移动端|是|否|否|
|我的收藏|前端 & 移动端|是|否|是|
|我的爆料|前端 & 移动端|是|否|是|
|登录信息查询|前端 & 移动端|是|否|是|
|商品分类与商家导航|前端 & 移动端|是|否|否|
