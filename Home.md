##接口文档V0.1

####创建接口
* URL : `http://api.yosneaker.com/v01/articles`
* Method : POST

#####参数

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
#####响应
```javascript
     {
        'type':'SUCCESS',
        'content':1 //测评id
     }
```

####上传图片

* URL : `http://api.yosneaker.com/resources`
* Method : POST

#####参数

```javascript
 {
     'name':'文件名',
     'image':'文件BASE64字符串',
     'extension':'文件扩展名'
}

```
#####响应
```javascript
     {
        'type':'SUCCESS',
        'content':'图片的绝对路径'
     }
```


####获取图片
* URL : `http://api.yosneaker.com/resources/generic/{图片的绝对路径}`
* Method : GET

#####参数
无
#####响应
二进制流