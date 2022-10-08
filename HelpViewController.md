# HelpViewController

Controls the help screen and ensures the correct text is displayed

``` swift
class HelpViewController: UIViewController 
```

## Inheritance

`UIViewController`

## Properties

### `textField`

``` swift
@IBOutlet weak var textField: UITextView!
```

## Methods

### `viewDidLoad()`

``` swift
override func viewDidLoad() 
```

### `setHelpText()`

Sets the help text to the correct message for the current screen.
Determined by the current screen as defined in User. Pulls text from static class Help in HelpText.swift

``` swift
func setHelpText()
```

### `dismissTapped(_:)`

Dismisses the help screen showing the underlying screen again

``` swift
@IBAction func dismissTapped(_ sender: Any) 
```
