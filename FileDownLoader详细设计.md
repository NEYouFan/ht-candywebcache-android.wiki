## TaskID计算方法
根据下载`URL`和保存路径做字符串拼接，计算`md5`值，取`md5`字符串的`hashcode`作为`TaskID`

## 流程及接口
任务的启动暂停和取消可以通过DownloadTask的`start`、`resume`、`pause`、`cancel`接口进行。重复新建相同的任务并进行start操作则维护一个相同任务的集合，所有的任务都将收到回调

##### start接口流程
在这个流程中，将会对相同ID的任务进行处理，创建或者加入相同任务ID对应的集合，如果目前该ID的任务还没有开始下载或者进入等候队列，则根据线程池中的情况决定开始任务或者进行等待

 ![下载Start流程图.png](http://nos.netease.com/knowledge/ebb9ec19-0593-451e-89aa-efaf517b2fc2?download=下载Start流程图.png) 
##### pause接口流程
pause的任务需要检测是否已经处在运行状态了，如果在运行中，则需要向运行任务发送暂停通知，由任务来决定暂停时机。如没有运行中则直接修改状态进行通知，并删除内部所有关于该Task的记录

 ![下载Pause流程图.png](http://nos.netease.com/knowledge/aaddef7f-4b2f-436b-9f5a-5d8e273150b7?download=下载Pause流程图.png)
##### cancel接口流程
cancel的任务需要检测是否已经处在运行状态了，如果在运行中，则需要向运行任务发送取消通知，由任务来决定取消并删除文件。如没有运行中则直接修改状态进行通知，并删除内部所有关于该Task的记录、数据库记录和已下载的文件

![下载Cancel流程图.png](http://nos.netease.com/knowledge/f5281859-29a9-494e-9ba2-fcd489f23626?download=下载Cancel流程图.png)
##### 下载过程的执行流程
下载任务的执行过程主要分为三部分

* 任务的准备，预处理任务状态，检查文件可用性
* 根据请求的结果进行下载数据接收的预处理，例如不支持Range的情况下需要删除原来文件进行重新下载
* 循环读取下载数据
![下载任务执行流程图.png](http://nos.netease.com/knowledge/fe326049-c199-42e2-a791-4ff9becf8152?download=下载任务执行流程图.png) 

- 文件名将会在首次下载从`URL`中进行分析，目前没有处理无法从URL分析文件名的情况，以后需要对重定向`302`、`URL`无法获取文件名、从`Content-Disposition`等进行处理
- 文件大小会在请求成功后从`Content-Length`获取,当服务器使用`Chunked`的时候，无法获取文件大小，则设置为`-1`
- 是否支持断点续传主要根据返回的请求`Header`中是否设置了`Accept-Ranges`或者`Content-Range`来判断，有些并没有设置`Accept-Ranges`只设置了`Content-Range`
