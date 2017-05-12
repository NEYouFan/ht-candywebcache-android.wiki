## Webapp本地资源的目录组织结构

所有WebApp的本地缓存资源统一存放于同一个目录下，记为`cacheDir`。用户可对该目录的路径进行定制，也可以采用默认路径。在用户未进行定制的情况下，默认的本地缓存资源目录路径为`[external storage directory]/netease/webcache`。

所有的WebApp的文件及资源存放在路径为`[cachedir]/webapps`的目录下。

下载模块所下载的临时文件存放在路径为`[cachedir]/download`的目录下。

每一个特定WebApp的相关文件存放于路径为`[cachedir]/webapps/[appid]/`的目录下。`[cachedir]/webapps/[appid]/`目录下主要有两项内容，其中`[cachedir]/webapps/[appid]/[appid].zip`为该WebApp的最新版全量包，`[cachedir]/webapps/[appid]/res`为该WebApp的所有静态资源解压后的存放路径。

受保护文件，如下载模块的database文件及缓存文件管理的database文件等，统一保存于同一个目录下，记为`protectedFilesPath`。用户可对该路径进行定制，也可以采用默认的路径。在用户未进行定制的情况下，默认的受保护文件路径为`App的files目录`下的`webcache`目录。下载模块的database文件及缓存文件管理的database文件存放于`[protectedFilesPath]/database/`目录下。

支持的Url所对应资源文件的本地存放位置为：`[cachedir]/webapps/[appid]/res/[filepath]`。

不同webapp的文件完全隔离保存，以方便在diff包应用过程中的任何阶段发生错误时的回退。

访问资源的过程：
1. 根据Url及保存的Domain与WebApp的映射关系查找该Url所对应的domain，及该Url所对应的文件的`filePath`。
2. 根据前一步中取得的domain，及Domain与WebApp的映射关系查找WebApp info。
3. 利用第1步中获取的`filePath`及WebApp信息，构造内存缓存中该文件的key，并尝试从内存缓存中获取该资源。
4. 前一步没有获得所请求的资源的情况下，根据`filePath`及WebApp信息，查找所请求资源的本地保存路径，并将文件加载进内存。
5. 将资源返回给调用者。

## 主要的类及接口

### CacheManager
对外提供访问接口。

`CacheManager` 定义了如下的 Diff 包应用错误码：

* DIFF_SUCCESS：WebApp增量更新或全量更新时，更新成功。
* DIFF_ERROR_UNKNOWN：WebApp增量更新或全量更新时，更新失败，错误原因未知。
* DIFF_ERROR_INVALID_LOCAL_FILE：WebApp增量更新时，由于本地保存的完整包被破坏而导致更新失败。
* DIFF_ERROR_INVALID_DIFF_FILE：WebApp增量更新时，增量的diff文件无效而导致的更新失败。
* DIFF_ERROR_DIFF_FILE_UNSUPPORTED：WebApp增量更新时，增量包的格式不支持所导致的更新失败。
* DIFF_ERROR_DIFFAPPLIED_FAILED：WebApp增量或全量更新过程进行失败，而导致的更新失败。
* DIFF_ERROR_INVALID_PATCHED_FILE：WebApp增量更新时，该错误码用以指示应用diff包之后产生的新包无效而导致的更新失败。WebApp全量更新时，该错误码则用以指示下载到的全量包无效而导致的更新失败。

CacheManager 还定义了下载的包类型：
* PkgType：包的类型，PkgDiff为diff包，PgkFull为完整包。

### WebappInfo
Webapp信息。

WebappInfo类定义了如下几种状态：
* WEBAPP_STATUS_INIT：WebApp处于初始状态。
* WEBAPP_STATUS_LOCAL_LOAD_START：WebApp处于APK中打包的本地包的加载开始状态。
* WEBAPP_STATUS_LOCAL_LOAD_FAILED：WebApp处于APK中打包的本地包的加载结束，最终失败的状态。
* WEBAPP_STATUS_UPDATE_START：WebApp处于版本更新进行中的状态。
* WEBAPP_STATUS_OUT_OF_DATE：WebApp处于版本更新结束后，但更新失败的状态。
* WEBAPP_STATUS_DELETE_START：WebApp处于被删除进行中的状态。
* WEBAPP_STATUS_DELETED：WebApp处于被删除执行结束的状态。
* WEBAPP_STATUS_AVAILABLE：WebApp处于可访问状态。
* WEBAPP_STATUS_BROKEN：WebApp处于损坏状态。

这9种状态中，WEBAPP_STATUS_LOCAL_LOAD_START，WEBAPP_STATUS_UPDATE_START，WEBAPP_STATUS_DELETE_START等为过程状态，WebApp处于这些状态中时，将不能启动APK中本地包的加载，版本更新及删除的过程。其余状态为结果状态，APK中本地包的加载，版本更新及删除的过程将根据具体状态的不同而有不同的行为。WebApp不处于WEBAPP_STATUS_AVAILABLE状态中时，该WebApp的资源将无法被访问。

WebappInfo类维护如下的WebApp信息：
* String mWebappName：一个WebApp的appid，用于标识一个WebApp。
* String mCachedDirPath：WebApp文件保存的根目录的路径。
* String mVerStr：版本号。
* long mVerNum：版本号的整数形式，用以快速进行比较。
* String mPkgFilePath：本地完整包的路径。
* String mPkgFileMd5：本地完整包的MD5。
* String mFullUrl：当前版本WebApp完整包的下载地址。
* Set<String> mDomains：可用以访问该WebApp的资源的domains集合。
* Map<String, FileInfo> mFileInfos：该WebApp所包含的全部文件的相关信息，其中key为资源的相对路径。
* long mCacheSize：该WebApp所占用的全部磁盘空间的大小。

### FileInfo
文件信息。
FileInfo类定义了如下几种文件状态：
* FILE_STATUS_GOOD：文件处于可用状态。
* FILE_STATUS_BROKEN：文件处于损坏状态。

FileInfo类维护如下的文件信息：
* mMd5：文件的MD5。
* mLocalPath：文件的本地保存路径。
* mAppname：文件所属的WebApp的appid。
* mUrl：文件的Url，相对Url。
* mAccessCount：文件的访问计数：用以优化WebApp文件的缓存策略。
* mStatus：文件的状态，用以指示该文件是否可访问。

### Cache
用于处理文件资源的存取，内部控制缓存的大小，实现缓存的替换策略等。

提供操作如下：
* Entry get(String key)：取数据。
* void put(String key, Entry entry)：存数据
* void initialize()：
* void invalidate(String key, boolean fullExpire)：无效某数据项。
* void remove(String key)：移除某数据项。
* void clear()：清空缓存

#### Entry
缓存项。

### MemBasedCache
基于内存的缓存类，Cache接口的实现。

### DatabaseManager
数据库管理器，用以管理数据文件的创建，数据库表的创建及对于数据库的增删查改。

### CacheDatabaseHelper
数据操作辅助类，用于控制对数据文件的操作，包括创建、打开、初始化等。

### Patcher
diff包应用接口。

### CourgettePatcher
运用Courgette算法应用diff包。

### BsdiffPatcher implements Patcher
运用bsdiff算法应用diff包。

### FileUtils
提供实用的文件操作，所有方法以static形式提供，以便于访问、线程安全及测试。

### Md5Utils
提供实用的MD5操作，所有方法以static形式提供，以便于访问、线程安全及测试。

### DESUtils
提供实用的DES操作，所有方法以static形式提供，以便于访问、线程安全及测试。

### Base64
提供实用的Base64相关编解码操作。

### EnDecryptionUtils
提供MD5的加解密操作。CandyWebCache采用MD5+DES＋Base64的方案来保护所传输的文件的安全，该类提供实用方法实现这一方案的加解密。

## 几个主要过程的执行

### Apply diff
Apply diff的过程，首先会根据更新的类型（全量更新还是差量更新）及相应WebApp的本地状态来确定后续的更新是否具有执行的条件，若执行的条件满足，则将该WebApp置为`更新进行中`状态，否则返回错误码并退出。

具体的执行条件为：
  * 若找不到该WebApp的信息，则说明本地不存在该WebApp相关的任何内容，则要求更新的类型必须是全量更新。
  * 能找得到该WebApp的信息，但首先要求该WebApp不处于`过程状态`中才进行更新。`过程状态`指`WEBAPP_STATUS_LOCAL_LOAD_START`、`WEBAPP_STATUS_UPDATE_START`及`WEBAPP_STATUS_DELETE_START`。
  * 能找得到该WebApp的信息，对于差量更新还有一些额外的限制，即该WebApp处于完整有效的状态时，更新才能进行。

执行条件检查结束，发现可以进行更新时，根据更新的类型及相应WebApp的本地状态，而又有如下的几种处理方式：

(1). 全量更新，本地不存在该WebApp。

```flow
st=>start: Start
e=>end
op_check_pkg_validation=>operation: 根据MD5值检查全量包的有效性。
cond_check_pkg_validation=>condition: 全量包有效?
op_failed_return=>operation: 更新失败，将该WebApp置于更新失败
状态，返回错误码退出。
op_mv_pkg_file=>operation: 将全量包文件移至该WebApp的目录下。
cond_mv_pkg_file=>condition: 移动成功？
op_unpack_and_create_index=>operation: 解压缩WebApp的全量包并为该WebApp
的所有资源文件创建索引信息。
cond_unpack_and_create_index=>condition: 解压缩及索
引创建成功？
op_success_return=>operation: 更新WebApp状态为Available状态，
并成功退出。
st->op_check_pkg_validation
op_check_pkg_validation->cond_check_pkg_validation
cond_check_pkg_validation(no)->op_failed_return
cond_check_pkg_validation(yes)->op_mv_pkg_file
op_mv_pkg_file->cond_mv_pkg_file
cond_mv_pkg_file(no)->op_failed_return
cond_mv_pkg_file(yes)->op_unpack_and_create_index
op_unpack_and_create_index->cond_unpack_and_create_index
cond_unpack_and_create_index(no)->op_failed_return
cond_unpack_and_create_index(yes)->op_success_return
op_failed_return->e
op_success_return->e
```

(2). 全量更新，本地已存在该WebApp。

```flow
st=>start: Start
e=>end
op_mv_pkg_file=>operation: 将全量包文件移至该WebApp的目
录下并以特定临时文件名命名。
cond_mv_pkg_file=>condition: 移动并重命
名成功？
op_delete_pkg_file=>operation: 删除新版全量包文件。
op_failed_return=>operation: 更新失败，将该WebApp置于更新
失败状态，返回错误码退出。
op_check_pkg_validation=>operation: 根据MD5值检查全量包的有效性。
cond_check_pkg_validation=>condition: 全量包有效?
op_unpack_pkg=>operation: 将新版的WebApp全量包解压
缩至特定的临时文件夹下。
cond_unpack_pkg=>condition: 解压缩成功？
op_delete_unpacked_dir=>operation: 删除解压缩的临时文件夹。
op_bak_pkg_file=>operation: 将老版WebApp全量包
文件备份至特定位置。
op_mv_pkg_file_to_target=>operation: 将新版WebApp全量包
文件移至目标位置。
op_bak_files=>operation: 将老版WebApp缓存文件夹移
至特定的文件夹进行备份。
op_mv_files_to_target=>operation: 将新版WebApp缓存文
件夹移至目标位置。
op_create_index=>operation: 为新版WebApp的资源
文件创建索引信息。
op_update_success_status=>operation: 更新WebApp状态
为Available状态。
op_delete_bak_pkg_file=>operation: 删除备份的老
版全量包文件。
op_delete_bak_files=>operation: 删除备份的老版
已解压缓存文件。
op_success_return=>operation: 返回更新成功。
st->op_mv_pkg_file
op_mv_pkg_file->cond_mv_pkg_file
cond_mv_pkg_file(no)->op_delete_pkg_file
op_delete_pkg_file->op_failed_return
op_failed_return->e
cond_mv_pkg_file(yes)->op_check_pkg_validation
op_check_pkg_validation->cond_check_pkg_validation
cond_check_pkg_validation(no)->op_delete_pkg_file
cond_check_pkg_validation(yes)->op_unpack_pkg
op_unpack_pkg->cond_unpack_pkg
cond_unpack_pkg(no)->op_delete_unpacked_dir
op_delete_unpacked_dir->op_delete_pkg_file
cond_unpack_pkg(yes)->op_bak_pkg_file
op_bak_pkg_file->op_mv_pkg_file_to_target
op_mv_pkg_file_to_target->op_bak_files
op_bak_files->op_mv_files_to_target
op_mv_files_to_target->op_create_index
op_create_index->op_update_success_status
op_update_success_status->op_delete_bak_pkg_file
op_delete_bak_pkg_file->op_delete_bak_files
op_delete_bak_files->op_success_return
op_success_return->e
```

(3). 增量更新，本地已存在该WebApp。

```flow
st=>start: Start
e=>end
op_check_local_file=>operation: 根据保存的MD5值，检查WebApp
本地的全量包文件的有效性。
cond_check_local_file=>condition: 本地的全量包
文件有效？
op_check_diff_file=>operation: 根据传入的MD5值，检查
增量更新包的有效性。
cond_check_diff_file=>condition: 增量包文
件有效？
op_apply_patch=>operation: 应用diff文件创建新
版的全量包文件。
cond_apply_patch=>condition: diff文件应
用成功？
op_check_patched_file=>operation: 根据传入的MD5值，检查应用diff文件
产生的新版全量包文件的有效性。
cond_check_patched_file=>condition: 新版全量包
文件有效？
op_failed_return=>operation: 更新失败，将该WebApp置于更新
失败状态，返回错误码退出。
op_unpack_pkg=>operation: 将新版的WebApp全量包解压
缩至特定的临时文件夹下。
cond_unpack_pkg=>condition: 解压缩成功？
op_delete_unpacked_dir=>operation: 删除解压缩的临时文件夹。
op_bak_pkg_file=>operation: 将老版WebApp全量包
文件备份至特定位置。
op_mv_pkg_file_to_target=>operation: 将新版WebApp全量包
文件移至目标位置。
op_bak_files=>operation: 将老版WebApp缓存文件夹移
至特定的文件夹进行备份。
op_mv_files_to_target=>operation: 将新版WebApp缓存文
件夹移至目标位置。
op_create_index=>operation: 为新版WebApp的资源
文件创建索引信息。
op_update_success_status=>operation: 更新WebApp状态
为Available状态。
op_delete_bak_pkg_file=>operation: 删除备份的老
版全量包文件。
op_delete_bak_files=>operation: 删除备份的老版
已解压缓存文件。
op_success_return=>operation: 返回更新成功。
st->op_check_local_file
op_check_local_file->cond_check_local_file
cond_check_local_file(yes)->op_check_diff_file
cond_check_local_file(no)->op_failed_return
op_check_diff_file->cond_check_diff_file
cond_check_diff_file(yes)->op_apply_patch
cond_check_diff_file(no)->op_failed_return
op_apply_patch->cond_apply_patch
cond_apply_patch(yes)->op_check_patched_file
cond_apply_patch(no)->op_failed_return
op_check_patched_file->cond_check_patched_file
cond_check_patched_file(yes)->op_unpack_pkg
cond_check_patched_file(no)->op_failed_return
op_unpack_pkg->cond_unpack_pkg
cond_unpack_pkg(no)->op_delete_unpacked_dir
op_delete_unpacked_dir->op_failed_return
cond_unpack_pkg(yes)->op_bak_pkg_file
op_bak_pkg_file->op_mv_pkg_file_to_target
op_mv_pkg_file_to_target->op_bak_files
op_bak_files->op_mv_files_to_target
op_mv_files_to_target->op_create_index
op_create_index->op_update_success_status
op_update_success_status->op_delete_bak_pkg_file
op_delete_bak_pkg_file->op_delete_bak_files
op_delete_bak_files->op_success_return
op_success_return->e
op_failed_return->e
```

### 加载本地WebApp包
加载本地WebApp包的过程，首先会检查该WebApp的状态，并在状态满足执行条件时继续进行加载的动作。

具体的执行条件为：
1. 该WebApp尚未被解压过。
2. 或者该WebApp当前处于加载失败状态或损坏状态。

WebApp处于其他状态时，加载动作都不会继续执行。

执行条件检查结束，发现可以进行加载时，会立即将该WebApp置于`加载进行中`状态。随后执行加载过程。

```flow
st=>start: Start
e=>end
op_copy_local_file=>operation: 将WebApp文件包拷
贝至WebApp目录下。
cond_copy_local_file=>condition: 拷贝成功？
op_failed_return=>operation: 将WebApp置于加载
失败状态并退出。
op_unpack_and_crate_index=>operation: 解压缩WebApp文件包并为该WebApp
的所有缓存文件创建索引。
cond_unpack_and_crate_index=>condition: 解压缩及创
建索引成功？
op_success_return=>operation: 将WebApp置于Available，并退出。
st->op_copy_local_file
op_copy_local_file->cond_copy_local_file
cond_copy_local_file(no)->op_failed_return
op_failed_return->e
cond_copy_local_file(yes)->op_unpack_and_crate_index
op_unpack_and_crate_index->cond_unpack_and_crate_index
cond_unpack_and_crate_index(no)->op_failed_return
cond_unpack_and_crate_index(yes)->op_success_return
op_success_return->e
```

### 删除特定的本地WebApp
删除特定WebApp的过程，同样首先会检查WebApp的状态，只有当状态满足删除的执行条件时，删除过程才会进行，同时会在状态检查之后，将WebApp的状态置为`删除进行中`状态（WEBAPP_STATUS_DELETE_START）。

WebApp已存在，且不处于WEBAPP_STATUS_LOCAL_LOAD_START、WEBAPP_STATUS_UPDATE_START及WEBAPP_STATUS_DELETE_START中任何一种过程状态，也不处于`已删除`状态（WEBAPP_STATUS_DELETED）时，可以执行删除动作。

状态检查之后的执行过程大体如下图：

```flow
st=>start: Start
e=>end
op_clear_mem_cache=>operation:  清除内存缓存中保存的WebApp的所有文件资源。
op_delete_files=>operation: 删除磁盘上WebApp的所有文件。
op_clear_db_info=>operation: 清除数据库中保存的WebApp的所有缓存文件信息。
op_update_status=>operation: 将WebApp置为 已删除 状态。
st->op_clear_mem_cache
op_clear_mem_cache->op_delete_files
op_delete_files->op_clear_db_info
op_clear_db_info->op_update_status
op_update_status->e
```

### 资源访问

资源访问的过程大体如下图所示：

```flow
st=>start: Start
e=>end
op_get_domain=>operation: 根据资源的Url获得Domain，及资源的路径。
cond_get_domain=>condition: 获取成功？
op_get_webapp_info=>operation: 根据domain获取WebApp info
op_check_status=>operation: 检查WebApp的状态。
cond_check_status=>condition: WebApp处于
Available状态？
op_failed_return=>operation: 返回null退出。
op_get_fileinfo=>operation: 根据资源的路径，WebApp的
appid，及WebApp info，
获取资源的文件信息。
op_check_file_status=>operation: 检查文件的状态。
cond_check_file_status=>condition: 文件处于有效状态？
op_check_file_filter=>operation: 检查文件是否为不允许缓存的文件类型。
cond_check_file_filter=>condition: 文件允许缓存？
op_get_res_from_cache=>operation: 根据WebApp的appid及文件的
路径，尝试从内存缓存中获取资源。
cond_get_res_from_cache=>condition: 获取资源失败？
op_get_res_from_disk=>operation: 尝试从磁盘获取文件资源。
cond_get_res_from_disk=>condition: 获取资源成功？
op_store_mem_cache=>operation: 将资源存入内存缓存中。
op_success_return=>operation: 返回资源给调用者。
st->op_get_domain
op_get_domain->cond_get_domain
cond_get_domain(no)->op_failed_return
cond_get_domain(yes)->op_get_webapp_info
op_get_webapp_info->op_check_status
op_check_status->cond_check_status
cond_check_status(no)->op_failed_return
cond_check_status(yes)->op_get_fileinfo
op_get_fileinfo->op_check_file_status
op_check_file_status->cond_check_file_status
cond_check_file_status(no)->op_failed_return
cond_check_file_status(yes)->op_check_file_filter
op_check_file_filter->cond_check_file_filter
cond_check_file_filter(no)->op_failed_return
cond_check_file_filter(yes)->op_get_res_from_cache
op_get_res_from_cache->cond_get_res_from_cache
cond_get_res_from_cache(no)->op_success_return
cond_get_res_from_cache(yes)->op_get_res_from_disk
op_get_res_from_disk->cond_get_res_from_disk
cond_get_res_from_disk(no)->op_failed_return
cond_get_res_from_disk(yes)->op_store_mem_cache
op_store_mem_cache->op_success_return
op_success_return->e
op_failed_return->e
```

## CacheManager的线程安全
CacheManager状态的访问可能存在冲突的，主要为mDomainWebappInfos和mWebappInfos这两个于WebApp信息相关的状态。对于这两个状态，可能会进行修改的地方主要为加载本地WebApp包、Apply diff及删除一个特定WebApp等，需要读取这些状态的操作主要为资源访问，获取WebApp信息等操作。

为了保证对于这些状态的访问不发生冲突，在需要读取这些状态的操作中会首先加锁，然后访问，最后释放锁；在需要修改这些状态的地方，会首先加锁，然后更新状态，随后执行操作，随后加锁，最后更新状态并结束。