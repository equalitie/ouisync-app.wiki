# Android

We're using `AbstractFileProvider` ([here](https://github.com/equalitie/ouisync-plugin/blob/master/android/src/main/kotlin/ie/equalit/ouisync_plugin/PipeProvider.kt)) which returns `ParcelFileDescriptor`. Depending on the Android version and whether the file size is known, the `ParcelFileDescriptor` is either a pipe created with `ParcelFileDescriptor.createPipe()` or an object that supports seeking which is created using `StorageManager.openProxyFileDescriptor`.

# iOS
[UIActivityItemProvider](https://developer.apple.com/documentation/uikit/uiactivityitemprovider)
[Pipe](https://developer.apple.com/documentation/foundation/pipe)

https://www.idownloadblog.com/2019/04/24/macos-10-15-file-provider-extenson/

In [this video 1m:12s](https://developer.apple.com/videos/play/wwdc2021/10182/) they mention apple is deprecating FUSE.