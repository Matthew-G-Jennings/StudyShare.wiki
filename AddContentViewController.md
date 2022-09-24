# AddContentViewController

Allows a user to add content to a class

``` swift
class AddContentViewController: UIViewController 
```

## Inheritance

`UITableViewDataSource`, `UITableViewDelegate`, `UIViewController`

## Properties

### `filenames`

``` swift
var filenames: [String?] = []
```

### `selectedFile`

``` swift
var selectedFile: String = ""
```

### `previousSelection`

``` swift
var previousSelection = 0
```

### `contentVC`

``` swift
var contentVC: ClassContentViewController?
```

### `feedbackLabel`

``` swift
@IBOutlet weak var feedbackLabel: UILabel!
```

### `typeSelector`

``` swift
@IBOutlet weak var typeSelector: UIButton!
```

### `contentTable`

``` swift
@IBOutlet weak var contentTable: UITableView!
```

## Methods

### `viewDidLoad()`

``` swift
override func viewDidLoad() 
```

### `getFileNames()`

``` swift
func getFileNames() 
```

### `showLabel(_:_:)`

Sets label to the given String

``` swift
func showLabel(_ message: String, _ error: Bool) 
```

### `backTapped(_:)`

``` swift
@IBAction func backTapped(_ sender: Any) 
```

### `addTapped(_:)`

The add button has been tapped, confirm a file is selected and if so upload it to the firebase storage for this class

``` swift
@IBAction func addTapped(_ sender: Any) 
```

### `tableView(_:didSelectRowAt:)`

``` swift
func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) 
```

### `tableView(_:numberOfRowsInSection:)`

``` swift
func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int 
```

### `tableView(_:cellForRowAt:)`

``` swift
func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell 
```
