# RecordingViewController

``` swift
class RecordingViewController: UIViewController, UIImagePickerControllerDelegate & UINavigationControllerDelegate 
```

## Inheritance

`UIImagePickerControllerDelegate`, `UINavigationControllerDelegate`, `UIViewController`

## Properties

### `videoView`

``` swift
@IBOutlet weak var videoView: UIView!
```

## Methods

### `video(_:didFinishSavingWithError:contextInfo:)`

``` swift
@objc func video( // callback for video dialog
      _ videoPath: String,
      didFinishSavingWithError error: Error?,
      contextInfo info: AnyObject
    ) 
```

### `recordTapped(_:)`

``` swift
@IBAction func recordTapped(_ sender: Any) 
```

### `record(delegate:)`

``` swift
func record(delegate: UIViewController & UINavigationControllerDelegate & UIImagePickerControllerDelegate) 
```

### `imagePickerController(_:didFinishPickingMediaWithInfo:)`

``` swift
func imagePickerController(
        _ picker: UIImagePickerController,
        didFinishPickingMediaWithInfo info: [UIImagePickerController.InfoKey: Any]
    ) 
```

### `backTapped(_:)`

``` swift
@IBAction func backTapped(_ sender: Any) 
```

### `saveTapped(_:)`

``` swift
@IBAction func saveTapped(_ sender: Any) 
```

### `viewDidLoad()`

``` swift
override func viewDidLoad() 
```
