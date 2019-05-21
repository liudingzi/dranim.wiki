https://www.cnblogs.com/langtianya/p/3985306.html

```
//.h
extern "C"
{
    extern void outputAppendString (char *str1);
}

```

```
//.m
#import <Foundation/Foundation.h>
#import <AssetsLibrary/ALAsset.h>

#import <AssetsLibrary/ALAssetsLibrary.h>

#import <AssetsLibrary/ALAssetsGroup.h>

#import <AssetsLibrary/ALAssetRepresentation.h>

void outputAppendString (char *str1)
{
    NSString *path = [NSString stringWithUTF8String:str1];
    NSData *data = [NSData dataWithContentsOfFile:path];
    // 保存到本地相册
    ALAssetsLibrary *library = [[ALAssetsLibrary alloc] init];
    [library writeImageDataToSavedPhotosAlbum:data metadata:nil completionBlock:^(NSURL *assetURL, NSError *error) {
        NSLog(@"Success at %@", [assetURL path] );
    }] ;
}

```

```
倒入AssetsLibrary.framework框架
```
```
//paiter.cs

	[DllImport("__Internal")]
	static extern void outputAppendString (string str1);




		outputAppendString(GameInfo.storeRootFile + "/" + projectFileName + ".gif");


```