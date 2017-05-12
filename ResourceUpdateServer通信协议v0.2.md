
|序号|修改版本|修改内容|修改人|修改日期|备注|
|:--:|:--:|:--:|:--:|:--:|:--:|
|1|v0.2|（1）添加打包方式、压缩方式、diff方式(2)响应中userData添加用户标识信息用户名、设备ID|张建伟|2017/03/28|为了支持首包压缩和根据用户信息定位问题的需求|


## 术语说明

M:must

O:optional

## 上传请求

#### webapp

* 接口:   `/api/upload/webapp`

```
{
    [M]     version:0.1，   //协议版本号
    [M]     appID:kaola,   //应用名称
    [M]     platform:ios&android,   //资源包支持平台，多个平台用“&”分隔
    [M]     resID:login,   //上传资源包名称
    [M]     resPath:kaola/resource.zip,   //上传资源包本地路径
    [O]     resVersion:0.1.0        //资源包版本号，如果上传没有带该字段，服务器会为资源包自动生成一个版本号，如果上传时带了该字段，则使用该字段的值
    [O]     diffCount:5,   //本资源包上传之后，服务端与历史版本做diff的个数，最小0，最大10，默认0。如果个数超过服务端所拥有历史资源包个数，则使用实际历史资源包个数。如果不需要增量更新，则不需要传该字段
    [O]     userData:"{ //用户自定义数据
                    domains:["www.126.com","www.163.com"]  //webapp资源支持域名
                }"   
}

```

#### hotfix

* 接口:   `/api/upload/hotfix`

```
{
    [M]     version:0.1，   //协议版本号
    [M]     appID:kaola,   //应用名称
    [M]     platform:ios&android,   //本资源包支持平台，多个平台用“&”分隔
    [M]     resID:hotfix_v201607,   //上传资源包名称
    [M]     resPath:kaola/hotfix_v201607.zip,   //上传资源包本地路径
    [O]     resVersion:0.1.0        //资源包版本号，如果上传没有带该字段，服务器会为资源包自动生成一个版本号，如果上传时带了该字段，则使用该字段的值
    [O]     diffCount:5,   //本资源包上传之后，服务端与历史版本做diff的个数，最小0，最大10，默认0。如果个数超过服务端所拥有历史资源包个数，则使用实际历史资源包个数。如果不需要增量更新，则不需要传该字段 
    [O]     userData:"{ //用户自定义数据
                        appVersion:1.0.0   //本资源包修复的应用版本号
                }"   
}

```



## 更新请求

#### webapp

* 接口：`/api/version_check/webapp`

request:

```
    {
        [M]     version:0.1，   //协议版本号
        [M]     appID:kaola,   //应用名称
        [M]     appVersion:1.0.0,   //应用版本号
        [M]     platform:ios,           //应用平台
        [O]     isDiff:true,   //是否请求增量包，默认false
        [O]     autoFill:true,   //对于appInfos中没有的同类型资源，是否自动补全返回未在请求列表中的webapp，默认false
        [O]     resInfos:[{   //应用本地资源包信息
                        resID:login,
                        resVersion:20160723
                    
                    },
                    {
                        resID:exit,
                        resVersion:20160723
                    
                    }],
        [O]     userData:"" //额外用户信息                    
    }

```

#### hotfix

* 接口：`/api/version_check/hotfix`

request:

```
    {
        [M]     version:0.1，   //协议版本号
        [M]     appID:kaola,   //应用名称
        [M]     appVersion:1.0.0,   //应用版本号
        [M]     platform:android,           //应用平台
        [O]     isDiff:false,   //是否请求增量包，默认false
        [O]     autoFill:false,   //对于appInfos中没有的同类型资源，是否自动补全返回未在请求列表中的webapp，默认false
        [O]     resInfos:[{   //应用本地资源包信息
                        resID:hotfix_v201607,
                        resVersion:20160723
                    
                    }],
        [O]     userData:"{
        				userId:"加密的用户名",
        				deviceId:设备唯一标识
        		}" //额外用户信息                    
    }

```

## 更新响应

#### 响应格式

``` 
        {
            code:401, 
            errMsg:"协议版本不支持"  //其他错误带上响应的错误信息
```

``` 
        {
            code:200, 
            errMsg:"", 
            data:{
                resInfos:
                    [   
                        {
                            resID:"res0",
                            state:0
                        },
                        {
                            resID:"res1",
                            state:1,
                            resVersion:"20160531",
                           diffUrl:"http://test/res1.diff",
                           diffMd5:"763w7we9r89q0wer7eq8r78.."
                           fullUrl:"http://test/res1.rar",
                           fullMd5:"6787678sdjfhjhdfjal998..",
                           packageMode:"zip",
                           compressMode:"gzip",
                           diffMode:"bsdiff",
                           userData:"{
                            "domains":[
                                    "www.163.com/public",
                                    "www.m.163.com/public"
                                ]
                           }"
                        },
                        {
                            resID:"res2",
                            state:2
                        },
                        {
                            resID:"res3",
                            state:3,
                            resVersion:"20160631",
                           fullUrl:"http://test/res3.rar",
                           fullMd5:"6787678sdjfhjhdfjal998..",
                           packageMode:"zip",
                           compressMode:"gzip",
                           diffMode:"bsdiff",
                           userData:"{
                            "domains":[
                                    "www.kaola.com/public",
                                    "www.m.kaola.com/public"
                                ]
                           }"
                        }               
                    
                    ]
            }
        }
```




code值：

```
{
    200,        //请求成功响应
    401,        //协议版本不支持
    402,        //appID不支持
    501,        //服务器错误
    601         //其他错误
    
}

```

state值:

```
{
    0 ,     //本地资源已经是最新包，无需更新
    1 ,     //本地资源需要更新
    2 ,     //请求资源不存在
    3       //请求中未携带资源信息，是自动补全资源信息
}

```




#### webapp


response:

``` 
        {
            code:200, 
            errMsg:"", 
            data:{
                resInfos:
                    [   
                        {
                            resID:"res0",
                            state:1,
                            resVersion:"20160531",
                           diffUrl:"http://test/res.diff",
                           diffMd5:"763w7we9r89q0wer7eq8r78.."
                           fullUrl:"http://test/res0.rar",
                           fullMd5:"6787678sdjfhjhdfjal998..",
                           packageMode:"zip",
                           compressMode:"gzip",
                           diffMode:"bsdiff",
                           userData:"{
                            "domains":[
                                    "www.163.com/public",
                                    "www.m.163.com/public"
                                ]
                           }"
                        },
                        {
                            resID:"res1",
                            state:1,
                            resVersion:"20160631",
                           diffUrl:"http://test/res.diff",
                           diffMd5:"763w7we9r89q0wer7eq8r78.."
                           fullUrl:"http://test/res1.rar",
                           fullMd5:"6787678sdjfhjhdfjal998..",
                           packageMode:"zip",
                           compressMode:"gzip",
                           diffMode:"bsdiff",
                           userData:"{
                            "domains":[
                                    "www.126.com/public",
                                    "www.m.126.com/public"
                                ]
                           }"
                        }           
                    
                    ]
            }
        }
```

#### hotfix

response:

``` 
        {
            code:200, 
            errMsg:"", 
            data:{
                resInfos:
                    [   
                        {
                            resID:"res0",
                            state:1,
                            resVersion:"20160531",
                            packageMode:"zip",
                           compressMode:"gzip",
                           diffMode:"bsdiff",
                           fullUrl:"http://test/res0.rar",
                           fullMd5:"6787678sdjfhjhdfjal998.."
                        }               
                    ]
            }
        }
```


## 服务端逻辑说明

匹配资源包必须相等的字段

* webapp

    * appID
    * resID

    
    
* hotfix

    * appID
    * appVersion
    * platform
