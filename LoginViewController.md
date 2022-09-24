# LoginViewController

Allows a user to log in to a pre-existing account
If the provided credentials are correct, transitions the user to the home screen

``` swift
class LoginViewController: UIViewController 
```

## Inheritance

`UIViewController`

## Properties

### `emailTextField`

``` swift
@IBOutlet weak var emailTextField: UITextField!
```

### `passwordTextField`

``` swift
@IBOutlet weak var passwordTextField: UITextField!
```

### `loginButton`

``` swift
@IBOutlet weak var loginButton: UIButton!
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

### `loginButtonTapped(_:)`

Performs the login operation for a user.
If valid user data is entered, will transition the user to the home screen.

``` swift
@IBAction func loginButtonTapped(_ sender: Any) 
```

### `validateFields()`

Validates the fields are correct

``` swift
func validateFields() -> String? 
```

#### Returns

A String with an error message if invalid, otherwise nil

### `showError(_:)`

Sets error label to the given String

``` swift
func showError(_ message: String) 
```

### `transitionToHome()`

Initilizes the home screen view controller and navigates to it

``` swift
func transitionToHome() 
```
