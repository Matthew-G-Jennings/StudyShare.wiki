# ShowTranscriptionViewController

Displays a transcription, the source of this transcription can be either local or remote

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

### `remote`

``` swift
var remote = true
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

### `loadFileToTextRemote()`

``` swift
func loadFileToTextRemote() 
```

### `loadFileToTextLocal()`

``` swift
func loadFileToTextLocal() 
```

### `likeButtonTapped(_:)`

``` swift
@IBAction func likeButtonTapped(_ sender: Any) 
```

### `backButtonTapped(_:)`

``` swift
@IBAction func backButtonTapped(_ sender: Any) 
```
