# Extensions

- [instantiate(storyboardName:,storyboardId:)](UIViewContoller#instantiatestoryboardnamestoryboardid)
- [topLayerViewController()](UIViewContoller#toplayerviewcontroller)
- [meo.isAppeared](UIViewContoller#meoisappeared)


# instantiate(storyboardName:,storyboardId:)

StoryboardからViewControllerを生成する補助関数

## Declaration

```Swift
public static func instantiate(storyboardName:String? = nil,
                               storyboardId:String? = nil) -> Self
```

## Parameters

### storyboardName

Storyboardの名前を指定する．nilの場合は呼び出した時のクラス名が使われる

### storyboardId

Storyboard内のViewControllerを指定するID．nilの場合は呼び出した時のクラス名が使われる

## Return Value

指定したStoryboardからViewControllerを生成する

## Discussion

StoryboardからViewControllerを生成するのが多いときに便利

```Swift
let vc = SampleViewController.instantiate()
```

# topLayerViewController()

現在表示されてるViewControllerの中でも最も手前にあるViewControllerを取得する

## Declaration

```Swift
static func topLayerViewController() -> UIViewController?
```

## Parameters

なし

## Return Value

最も手前にあるViewController型

## Discussion

なし

# meo.isAppeared


ViewController.viewがいま表示されているか判定する

## Declaration

```Swift
public var isAppeared: Bool
```

## Parameters

なし

## Return Value

いま表示されていれば```true```，そうでなければ```false```

## Discussion

```Swift
let vc: UIViewController = ...
let isAppeard: Bool = vc.meo. isAppeared
```
