## TinyDownloader
[![license](http://img.shields.io/badge/license-BSD3-brightgreen.svg?style=flat)](https://github.com/TheoTian/TinyDownloader/blob/master/LICENSE)
[![release](http://img.shields.io/badge/release-v1.0-brightgreen.svg?style=flat)]()

Android平台上的轻量级下载器，暂时只支持了HTTP下载，暂时并不支持HTTPS。未来将支持更多的下载方式。

现在提供了两种下载方式。

1.   常规.
> 单线程串行下载。

2.   分段并行下载
> 将资源划分为多个段，每个段开启一个线程并行下载

## 开始
详情请看DEMO

#### 创建下载器

```
mDownloader = DownloaderFactory.create(DownloaderFactory.Type.MULTI_SEGMENT, task);
if (mDownloader != null) {
    mDownloader.setListener(mDownloadListener);
    mDownloader.create();
}
```

#### 开始

```
mDownloader.start();
```

#### 暂停
```
mDownloader.pause();
```

#### 载入断点续传数据

载入断点续传数据，该数据是DownloadListener的onSaveInstance方法的data参数。

```
 mDownloader = DownloaderFactory.load(FileUtil.readFile(new File(mTempPath)));
 if (mDownloader != null) {
     mDownloader.setListener(mDownloadListener);
 }
```
#### 下载器监听
```
interface DownloadListener {

        void onCreated(Task task, SnifferInfo snifferInfo);

        void onStart(Task task);

        void onPause(Task task);

        void onProgress(Task task, long total, long down);

        void onError(Task task, int error, String msg);

        void onComplete(Task task, long total);

        /**
         * callback resume-data
         * this will call after paused.
         * you can use the data to load and continue download from paused position.
         *
         * @param task
         * @param data resume data
         */
        void onSaveInstance(Task task, byte[] data);
    }
```

## 支持
有问题请联系我

## License
Tinker is under the BSD license. See the [LICENSE](https://github.com/TheoTian/TinyDownloader/blob/master/LICENSE) file for details.

## Preview
<img src="https://github.com/TheoTian/TinyDownloader/blob/master/asserts/show_demo.gif" width="180" height="320" alt="show_demo"/>

