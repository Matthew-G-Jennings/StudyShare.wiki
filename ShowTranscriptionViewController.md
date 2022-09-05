# ShowTranscriptionViewController

``` swift
class ShowTranscriptionViewController: UIViewController 
```

## Inheritance

`UIViewController`

## Properties

### `filepath`

``` swift
var filepath: String?
```

### `filename`

``` swift
var filename: String?
```

### `transcriptionTitle`

``` swift
@IBOutlet weak var transcriptionTitle: UILabel!
```

### `transcriptionView`

``` swift
@IBOutlet weak var transcriptionView: UITextView!
```

## Methods

### `viewDidLoad()`

``` swift
override func viewDidLoad() 
```

### `loadFileToText()`

``` swift
func loadFileToText() 
```

### `likeButtonTapped(_:)`

``` swift
@IBAction func likeButtonTapped(_ sender: Any) 
```

### `backButtonTapped(_:)`

``` swift
@IBAction func backButtonTapped(_ sender: Any) 
```
