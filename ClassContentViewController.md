# ClassContentViewController

Displays the remote content for a given class
Allows a user to select and view existing content and provides navigation to allow
more content to be added

``` swift
class ClassContentViewController: UIViewController 
```

## Inheritance

`UITableViewDataSource`, `UITableViewDelegate`, `UIViewController`

## Properties

### `name`

``` swift
var name: String?
```

### `filepath`

``` swift
var filepath: String?
```

### `filenames`

``` swift
var filenames: [String?] = []
```

### `previousSelection`

``` swift
var previousSelection = -1
```

### `classNameLabel`

``` swift
@IBOutlet weak var classNameLabel: UILabel!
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

### `newFileAdded(_:)`

Adds a new file.

``` swift
func newFileAdded(_ filename: String) 
```

### `getFileNames()`

Retreives the files available for this class from the remote bucket for this class.
Reloads the table once complete.

``` swift
func getFileNames() 
```

### `backButtonTapped(_:)`

Dismisses this screen and sets the current screen to home.

``` swift
@IBAction func backButtonTapped(_ sender: Any) 
```

### `tableView(_:didSelectRowAt:)`

``` swift
func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) 
```

### `prepare(for:sender:)`

``` swift
override func prepare(for segue: UIStoryboardSegue, sender: Any?) 
```

  - Parameters:
  - value:segue: The segue object containing information about the view controllers involved in the segue.
  - value: sender: The object that initiated the segue.

### `tableView(_:numberOfRowsInSection:)`

``` swift
func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int 
```

### `tableView(_:cellForRowAt:)`

``` swift
func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell 
```
