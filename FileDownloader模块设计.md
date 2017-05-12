
`FileDownloader `模块主要负责文件的下载，提供开始、结束、断点续传等功能，同时可以指定任务优先级、获取下载任务的进度和状态。

## FileDownloader模块对外功能
参见[需求分析文档](https://g.hz.netease.com/web-cache/dev-document/blob/master/CCVersionChecker/%E9%9C%80%E6%B1%82%E5%88%86%E6%9E%90.md)

* 下载路径可配置（有默认路径，可不配置）
* 下载任务可控制
    - start(resume)
    - pause
    - cancel
* 并发任务数可配置
* 任务优先级可配置
    - 优先级int值可由用户自己指定，只做大小判断
* 任务状态可获取（包括进度、出错或完成状态等）
    - 进度（文件总大小、已下载大小、当前下载速度）
    - 下载开始回调
    - 下载结束回调（下载文件保存路径）
    - 下载失败（原因）
* 请求的Request可以自定义（header或者body）

## FileDownloader模块数据结构
- `DownloadTaskData`:用于持久化任务数据或者对外查询任务时使用，`DownloadTask`内部类，包含
    * `int taskId`:任务`id`，根据`url`和`downloadPath`计算`md5`，取`hashcode`
    * `String url`:表示下载目标的地址
    * `Map<String,String> header`:额外的`header`，可以为空
    * `String body`:额外的`body`信息，可以为空
    * `Map<String, String> params`:额外的参数信息，可以为空
    * `String downloadPath`:下载文件保存路径，可以不设置
    * `String filename`:保存的文件名
    * `ProgressInfo progressInfo`:下载进度信息
    * `State state`:下载状态
    * `int errCode`:错误码
    * `String errMsg`:错误说明
    * `int priority`:优先级

- `DownloadTask`:下载相关的数据结构，用户下载文件时需要设置进来，包含
    * `DownloadTaskData downloadTaskData`:任务相关数据
    * `StateChangeListener stateChangeListener`:状态变化回调
- `ProgressInfo`:进度相关信息
    * `float percent`:下载百分比
    * `long transferredSize`:当前传输的字节数（单位Byte）
    * `long totalSize`:文件总大小字节数（单位Byte）
    * `float transferSpeed`:当前传输速度（单位B/s）
- `DownloadTaskState`:各种状态
    * `READY`:准备下载
    * `DOWNLOADING`:正在下载
    * `PAUSING`:暂停中
    * `CANCELLED`:取消
    * `DONE`:完成
    * `FAILED`:任务失败

## 对外接口

- `FileDownloadManager`:下载管理类，可以进行一些配置之类的
    * `init(Context context, String downloadDbDirPath, String downloadPath)`:初始化
    * `getInstance()`:获得一个管理类的单例
    * `setMaxConcurrentTask(int taskNum)`:设置最大的并发数
    * `List<DownloadTaskData> getRemainingTasks()`: 获取所有未完成任务的数据（已经完成的任务不会返回的）

- `DownloadTaskBuilder`:构造一个`DownloadTask`，`DownloadTask`内部类
    * `DownloadTaskBuilder setDownloadTaskData()`:通过保存的DownloadTaskData创建DownloadTask
    * `DownloadTaskBuilder setDownloadUrl()`:通过URL创建
    * `DownloadTaskBuilder setStateChangeListener()`:通过状态监听
    * `DownloadTaskBuilder setHeaders(Map<String, String> headers)`:添加额外的Request的Headers信息
    * `DownloadTaskBuilder setBody(String body)`:添加额外的body信息
    * `DownloadTaskBuilder setParams(Map<String, String> params)`:添加额外的参数信息
    * `DownloadTaskBuilder setDownloadPath(String key, String value)`:修改默认的下载路径
    * `DownloadTaskBuilder setPriority(int priority)`:修改默认的下载路径
    * `DownloadTask build()`:创建一个DownloadTask对象
- `DownloadTask`:数据已经在上面了，接口包括：
    * `start()`:开始下载，如果当前并发数已满，则可能加入到等待队列
    * `pause()`:暂停下载
    * `resume()`:恢复下载
    * `cancel()`:取消下载
    * `equals(DownloadTask downloadTask)`:判断两个任务是否相同，用于回调接口中判断回调属于哪个task
    * `setStateChangeListener()`:设置状态变化监听，由于监听可以在任务创建后再设置，所以必须开放接口出来
- `StateChangeListener`:任务状态更新回调，任务里面已经包含当前状态
    * `void onStateChanged(DownloadTask downloadTask, DownloadTaskState state)`    
    * `void onProgressChanged(DownloadTask downloadTask, ProgressInfo progressInfo)`

## 调用流程
新建下载任务调用示例

```java
FileDownloadManager fileDownloadManager = FileDownloadManager.getInstance();
DownloadTask downloadTask = new DownloadTask.DownloadTaskBuilder()
        .setDownloadUrl("http://img1.cache.netease.com/")
        .setStateChangeListener(new OnStateChangeListener() {
            @Override
            public void onStateChanged(DownloadTask downloadTask, DownloadTaskState state) {
                //do something
            }
            
            @Override
            public void onProgressChanged(DownloadTask downloadTask, ProgressInfo progressInfo) {
                //do something
            }
        }).build();
downloadTask.start();
```

获取未完成任务调用示例

```java
FileDownloadManager fileDownloadManager = FileDownloadManager.getInstance();
List<DownloadTaskData> downloadTaskDataList = getRemainingTasks();
if(downloadTaskDataList != null && !downloadTaskDataList.isEmpty()){
    for(DownloadTaskData downloadTaskData : downloadTaskDataList){
        //根据数据也可以做进一步的判断之类的
        //监听同上，不设置了，也可以单独设置
        DownloadTask downloadTask = new DownloadTask.DownloadTaskBuilder()
                .setDownloadTaskData(downloadTaskData)
                .build();
        downloadTask.resume();
    }
}
```