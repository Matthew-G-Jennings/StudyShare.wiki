# AddClassViewController

Allows the user to select from a list of preexisting classes and join them

``` swift
class AddClassViewController: UIViewController 
```

## Inheritance

`UITableViewDataSource`, `UITableViewDelegate`, `UIViewController`

## Properties

### `groups`

``` swift
var groups: [Group?] = []
```

### `groupsFiltered`

``` swift
var groupsFiltered: [Group?] = []
```

### `previousSelection`

``` swift
var previousSelection = -1
```

### `searchTable`

``` swift
@IBOutlet weak var searchTable: UITableView!
```

### `filterField`

``` swift
@IBOutlet weak var filterField: UITextField!
```

### `addButton`

``` swift
@IBOutlet weak var addButton: UIButton!
```

## Methods

### `viewDidLoad()`

``` swift
override func viewDidLoad() 
```

### `getGroups()`

``` swift
func getGroups() 
```

### `addTapped(_:)`

``` swift
@IBAction func addTapped(_ sender: Any) 
```

### `filterChanged(_:)`

``` swift
@IBAction func filterChanged(_ sender: Any) 
```

### `backTapped(_:)`

``` swift
@IBAction func backTapped(_ sender: Any) 
```

### `transitionToHome()`

Instantiates and transitions to the home view controller.
Necessary to force reloading of the class data.

``` swift
func transitionToHome() 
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
