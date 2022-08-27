# ShowVideoViewController

``` swift
class ShowVideoViewController: UIViewController, UIImagePickerControllerDelegate & UINavigationControllerDelegate 
```

## Inheritance

`UIImagePickerControllerDelegate`, `UINavigationControllerDelegate`, `UIViewController`

## Properties

### `videoTitle`

``` swift
@IBOutlet weak var videoTitle: UILabel!
```

### `videoView`

``` swift
@IBOutlet weak var videoView: UIView!
```

## Methods

### `viewDidLoad()`

``` swift
override func viewDidLoad() 
```

### `chooseVideo(_:)`

``` swift
@IBAction func chooseVideo(_ sender: AnyObject) 
```

### `likeButtonTapped(_:)`

``` swift
@IBAction func likeButtonTapped(_ sender: Any) 
```

### `backButtonTapped(_:)`

``` swift
@IBAction func backButtonTapped(_ sender: Any) 
```
