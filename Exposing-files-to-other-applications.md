# Android

We're using `AbstractFileProvider` ([here](https://github.com/equalitie/ouisync-plugin/blob/master/android/src/main/kotlin/ie/equalit/ouisync_plugin/PipeProvider.kt)) which returns `ParcelFileDescriptor`. Depending on the Android version and whether the file size is known, the `ParcelFileDescriptor` is either a pipe created with `ParcelFileDescriptor.createPipe()` or an object that supports seeking which is created using `StorageManager.openProxyFileDescriptor`.

TODO: Implement [Storage Access Framework (SAF)](https://developer.android.com/guide/topics/providers/document-provider)

# iOS
One suggestion was to use [UIActivityItemProvider](https://developer.apple.com/documentation/uikit/uiactivityitemprovider) to provide a
[Pipe](https://developer.apple.com/documentation/foundation/pipe) object. I haven't yet found an example of how this could work, normally there are examples how the `UIActivityItemProvider` would provide a URI to a file that is to be downloaded, which is not what we want. Even if possible, `Pipe` isn't the ideal object as it doesn't support seeking nor writing. Perhaps there is another object for that?

[This page](https://www.idownloadblog.com/2019/04/24/macos-10-15-file-provider-extenson/) mentions "The Document Provider" and "The File Provider" extensions. Further info about the File Provider extension and it's "replicated" and "non replicated" variants [here](https://developer.apple.com/documentation/fileprovider)

There is a Nextcloud iOS app that [uses the NSFileProviderExtension](https://github.com/nextcloud/ios/blob/master/File%20Provider%20Extension/FileProviderExtension.swift).

In [this video 1m:12s](https://developer.apple.com/videos/play/wwdc2021/10182/) they mention apple is ~~deprecating FUSE~~ deprecating kernel extensions which are needed for the existing fuse implementations (however, [this project](https://github.com/macos-fuse-t/fuse-t) works around that by providing a fuse-to-nfs layer, an idea possibly worth exploring further).

There is also [Finder Sync](https://developer.apple.com/documentation/findersync) but that's only for macOS.

There is an example of the [replicated file provider extension from Apple](https://developer.apple.com/documentation/fileprovider/replicated_file_provider_extension/synchronizing_files_using_file_provider_extensions).

# Windows

[Shell Namespace Extensions](https://learn.microsoft.com/en-us/windows/win32/shell/nse-works?redirectedfrom=MSDN) look interesting.