###接口文档V0.1

####创建接口
* URL : `/v01/articles`
* Method : POST

####参数

```javascript
 {
     'articleTitle':'标题',
     'articleDescription':'简介',
     'articleComment':'评论',
     'articleLevel':5,//星级
     'articleImages':'封面地址'
     'articleAuthorId':10,//作者id
     'articleCreateTime':'创建时间',
     'articleTrademarkId':1,//品牌id
     'articleModelId',1//型号id
     'items':[
         {
        'itemTitle':'测评项标题',
        'itemLevel':5,//测评项星级
        'itemContent':'内容'
        'itemImages':'图片地址,以逗号隔开,最多六张'
         }]
}

```
####响应
```javascript
     {
        'type':'SUCCESS',
        'content':{'articleid':1}
     }
```