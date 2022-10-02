# TranscriptionViewController

Allows the user to create a transcription from audio and save it locally

``` swift
class TranscriptionViewController: UIViewController, SFSpeechRecognizerDelegate 
```

## Inheritance

`SFSpeechRecognizerDelegate`, `UIViewController`

## Properties

### `feedbackLabel`

``` swift
@IBOutlet weak var feedbackLabel: UILabel!
```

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
var recognitionTask: SFSpeechRecognitionTask?
```

### `recognitionRequest`

``` swift
var recognitionRequest: SFSpeechAudioBufferRecognitionRequest?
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

### `showLabel(_:_:)`

Sets label to the given String

``` swift
func showLabel(_ message: String, _ error: Bool) 
```

### `saveValidate(fileName:)`

``` swift
func saveValidate(fileName: String) -> String? 
```

### `backTapped(_:)`

``` swift
@IBAction func backTapped(_ sender: Any) 
```
