# SignUpViewController

Allows the user to create a new account, provides fields for this purpose
On creation if the fields are valid, transtions the user to the home screen

``` swift
class SignUpViewController: UIViewController 
```

## Inheritance

`UIViewController`, `UIViewController`

## Properties

### `firstNameTextField`

``` swift
@IBOutlet weak var firstNameTextField: UITextField!
```

### `lastNameTextField`

``` swift
@IBOutlet weak var lastNameTextField: UITextField!
```

### `emailTextField`

``` swift
@IBOutlet weak var emailTextField: UITextField!
```

### `passwordTextField`

``` swift
@IBOutlet weak var passwordTextField: UITextField!
```

### `signUpButton`

``` swift
@IBOutlet weak var signUpButton: UIButton!
```

### `errorLabel`

``` swift
@IBOutlet weak var errorLabel: UILabel!
```

### `firstNameTextField`

``` swift
@IBOutlet weak var firstNameTextField: UITextField!
```

### `lastNameTextField`

``` swift
@IBOutlet weak var lastNameTextField: UITextField!
```

### `emailTextField`

``` swift
@IBOutlet weak var emailTextField: UITextField!
```

### `passwordTextField`

``` swift
@IBOutlet weak var passwordTextField: UITextField!
```

### `signUpButton`

``` swift
@IBOutlet weak var signUpButton: UIButton!
```

### `errorLabel`

``` swift
@IBOutlet weak var errorLabel: UILabel!
```

## Methods

### `viewDidLoad()`

``` swift
override func viewDidLoad() 
```

### `validateFields()`

Validates the fields are correct
Returns:​ String:​ Contains the error message if an error occurred, otherwise nil

``` swift
func validateFields() -> String? 
```

### `signUpTapped(_:)`

Attempts to create the user given the information supplied
If successful will transition to the home screen with this user logged in.

``` swift
@IBAction func signUpTapped(_ sender: Any) 
```

### `showError(_:)`

Displays an error in the UI label

``` swift
func showError(_ message: String) 
```

### `transitionToHome()`

Instantiates a home screen view controller and transitions to it.

``` swift
func transitionToHome() 
```

### `viewDidLoad()`

``` swift
override func viewDidLoad() 
```

### `validateFields(fname:lname:email:password:)`

Ensures the text fields contain valid input values.

``` swift
func validateFields(fname: String, lname: String, email: String, password: String) -> String? 
```

#### Parameters

  - fname: \[String\] The first name value for the new account being created.
  - lname: \[String\] The last name.
  - email: \[String\] The email address.
  - password: \[String\] The password.

#### Returns

String containing an error message if an error occurred, otherwise nil.

### `signUpTapped(_:)`

Attempts to create the user given the information supplied
If successful will transition to the home screen with this user logged in.

``` swift
@IBAction func signUpTapped(_ sender: Any) 
```

### `showError(_:)`

Displays an error in the UI label

``` swift
func showError(_ message: String) 
```

### `transitionToHome()`

Instantiates a home screen view controller and transitions to it.

``` swift
func transitionToHome() 
```
