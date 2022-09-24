# CreateClassViewController

``` swift
class CreateClassViewController: UIViewController 
```

## Inheritance

`UIViewController`, `UIViewController`

## Properties

### `createButton`

``` swift
@IBOutlet weak var createButton: UIButton!
```

### `paperCodeField`

``` swift
@IBOutlet weak var paperCodeField: UITextField!
```

### `paperDescField`

``` swift
@IBOutlet weak var paperDescField: UITextField!
```

### `yearField`

``` swift
@IBOutlet weak var yearField: UITextField!
```

### `semesterField`

``` swift
@IBOutlet weak var semesterField: UITextField!
```

### `institutionField`

``` swift
@IBOutlet weak var institutionField: UITextField!
```

### `errorLabel`

``` swift
@IBOutlet weak var errorLabel: UILabel!
```

### `existingGroups`

``` swift
var existingGroups: [String?] = []
```

### `createButton`

``` swift
@IBOutlet weak var createButton: UIButton!
```

### `paperCodeField`

``` swift
@IBOutlet weak var paperCodeField: UITextField!
```

### `paperDescField`

``` swift
@IBOutlet weak var paperDescField: UITextField!
```

### `yearField`

``` swift
@IBOutlet weak var yearField: UITextField!
```

### `semesterField`

``` swift
@IBOutlet weak var semesterField: UITextField!
```

### `institutionField`

``` swift
@IBOutlet weak var institutionField: UITextField!
```

### `errorLabel`

``` swift
@IBOutlet weak var errorLabel: UILabel!
```

### `existingGroups`

``` swift
var existingGroups: [String?] = []
```

## Methods

### `viewDidLoad()`

``` swift
override func viewDidLoad() 
```

### `createButtonTapped(_:)`

Attempts to create a new class given the provided information.
Sets up this class in firebase and in local static User.swift
If successful will also initialize a directory in firestore for this classes
content.

``` swift
@IBAction func createButtonTapped(_ sender: Any) 
```

### `getExistingGroups()`

Gets the identifiers for the groups that currently exist and stores them in
an array.
Used to ensure uniqueness and prevent duplicate groups

``` swift
func getExistingGroups()
```

### `validateFields()`

Validates the fields are free from errors
\-Returns:​ String containing the error message if an error occured, otherwise nil

``` swift
func validateFields() -> String? 
```

### `showError(_:)`

Displays the provided error message in error UI label
\-Parameters:​
\- message:​ String:​ The error message to display

``` swift
func showError(_ message: String) 
```

### `initStorage(_:)`

Initializes the firebase storage.
Should only be called from createButtonTapped and after full validation.
\-Returns:​ String:​ The error message if an error occurred, otherwise nil

``` swift
func initStorage(_ filePath: String) -> String? 
```

### `backTapped(_:)`

Dismisses this screen if the back button is tapped

``` swift
@IBAction func backTapped(_ sender: Any) 
```

### `transitionToHome()`

Instantiates and transitions to the home view controller.
Necessary to force reloading of the class data.

``` swift
func transitionToHome() 
```

### `viewDidLoad()`

``` swift
override func viewDidLoad() 
```

### `createButtonTapped(_:)`

Attempts to create a new class given the provided information.
Sets up this class in firebase and in local static User.swift
If successful will also initialize a directory in firestore for this classes
content.

``` swift
@IBAction func createButtonTapped(_ sender: Any) 
```

### `getExistingGroups()`

Gets the identifiers for the groups that currently exist and stores them in
an array.
Used to ensure uniqueness and prevent duplicate groups

``` swift
func getExistingGroups() 
```

### `validateFields()`

Validates the fields are free from errors
\-Returns:​ String containing the error message if an error occured, otherwise nil

``` swift
func validateFields() -> String? 
```

### `showError(_:)`

Displays the provided error message in error UI label
\-Parameters:​
\- message:​ String:​ The error message to display

``` swift
func showError(_ message: String) 
```

### `initStorage(_:)`

Initializes the firebase storage.
Should only be called from createButtonTapped and after full validation.
\-Returns:​ String:​ The error message if an error occurred, otherwise nil

``` swift
func initStorage(_ filePath: String) -> String? 
```

### `backTapped(_:)`

Dismisses this screen if the back button is tapped

``` swift
@IBAction func backTapped(_ sender: Any) 
```

### `transitionToHome()`

Instantiates and transitions to the home view controller.
Necessary to force reloading of the class data.

``` swift
func transitionToHome() 
```
