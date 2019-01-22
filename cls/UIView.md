# Extensions

- [instantiate(nibName:)](UIView#instantiatenibName)
- [meo.viewController](UIView#meoviewController)
- [meo.autolayoutSize(fixedWidth:)](UIView#meoautolayoutSizefixedWidth)
- [meo.addAndFitSubview(_ view:UIView)](UIView#meoaddAndFitSubviewviewUIView)
- [meo.setBackgroundImage(image:UIImage)](UIView#meosetBackgroundImageimage))
- [meo.exportedImage](UIView#meoexportedImage)

# instantiate(nibName:)

NibファイルからViewを生成する補助関数

## Declaration

```Swift
public static func instantiate(nibName:String? = nil) -> Self
```

## Parameters

### nibName

Nibファイルの名前を指定する．nilの場合は呼び出した時のクラス名が使われる


## Return Value

指定したNibファイルからViewを生成する

## Discussion

NibファイルからViewを生成するのが多いときに便利

```Swift
let vc = SampleView.instantiate()
```


# meo.viewController

viewがaddされているUIViewControllerを取得する

## Declaration

```Swift
public var viewController: UIViewController?
```

## Parameters

なし

## Return Value

自身をaddしているUIViewController型

## Discussion

MVC的にはアンチパターン．

```Swift
let v: UIView = ... 
let vc: UIViewController? = v.meo.viewController
```

# meo.autolayoutSize(fixedWidth:)

autolayoutで組んで生成したViewのサイズを取得する

## Declaration

```Swift
public func autolayoutSize(fixedWidth:CGFloat? = nil) -> CGSize
```

## Parameters

### fixedWidth

viewの固定幅．nilのときは自由幅

## Return Value

生成されるviewサイズ

## Discussion

生成されるviewのサイズを取得して，他のviewの位置制御するときなどに使用する．

```Swift
let v: UIView = ... 
let size = v.autolayoutSize(fixedWidth: UIScreen.main.bounds.width)
```

# addAndFitSubview(_ view:UIView)

view を addSubview したときにサイズも設定する

## Declaration

```Swift
public func addAndFitSubview(_ view:UIView)
```

## Parameters

### view

表示するview

## Return Value

なし

## Discussion

生成されるviewのサイズを取得して，他のviewの位置制御するときなどに使用する．

```Swift
let v: UIView = ... 
self.view.addAndFitSubview(v)
```

# meo.setBackgroundImage(image:)

背景に画像を設定する

## Declaration

```Swift
public func setBackgroundImage(image:UIImage)
```

## Parameters

### image

背景に設定する画像

## Return Value

なし

## Discussion


```Swift
let v: UIView = ... 
let image: UIImage = ...
v.meo.setBackgroundImage(image:image)
```

# meo.exportedImage

viewを画像にする

## Declaration

```Swift
public var exportedImage: UIImage?
```

## Parameters

なし

## Return Value

画像

## Discussion


```Swift
let v: UIView = ... 
let image: UIImage = v.meo.exportedImage****
```