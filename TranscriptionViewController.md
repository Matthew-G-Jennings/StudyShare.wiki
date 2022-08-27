# TranscriptionViewController

``` swift
class TranscriptionViewController: UIViewController, SFSpeechRecognizerDelegate 
```

## Inheritance

`SFSpeechRecognizerDelegate`, `UIViewController`

## Properties

### `fileNameField`

``` swift
@IBOutlet weak var fileNameField: UITextField!
```

### `transcriptionText`

``` swift
@IBOutlet weak var transcriptionText: UITextView!
```

### `beginButton`

``` swift
@IBOutlet weak var beginButton: UIButton!
```

### `speechRecognizer`

``` swift
let speechRecognizer        
```

### `recognitionTask`

``` swift
var recognitionTask         : SFSpeechRecognitionTask?
```

### `recognitionRequest`

``` swift
var recognitionRequest      : SFSpeechAudioBufferRecognitionRequest?
```

### `audioEngine`

``` swift
let audioEngine             
```

## Methods

### `setupSpeech()`

``` swift
func setupSpeech() 
```

### `startRecording()`

``` swift
func startRecording() 
```

### `viewDidLoad()`

``` swift
override func viewDidLoad() 
```

### `beginButtonTapped(_:)`

``` swift
@IBAction func beginButtonTapped(_ sender: UIButton) 
```

### `saveTapped(_:)`

``` swift
@IBAction func saveTapped(_ sender: UIButton) 
```

### `saveValidate()`

``` swift
func saveValidate() -> String?
```

### `backTapped(_:)`

``` swift
@IBAction func backTapped(_ sender: Any) 
```
