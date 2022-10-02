# HomeViewController

Home view, displays the users classes in a table allowing them to navigate to see the content in those classes
Provides navigate to other app functionality

``` swift
class HomeViewController: UIViewController, UITableViewDelegate, UITableViewDataSource 
```

## Inheritance

`UITableViewDataSource`, `UITableViewDelegate`, `UIViewController`

## Properties

### `classTable`

``` swift
@IBOutlet weak var classTable: UITableView!
```

### `selectedIndexPath`

``` swift
var selectedIndexPath: IndexPath?
```

## Methods

### `viewDidLoad()`

``` swift
override func viewDidLoad() 
```

### `tableView(_:numberOfRowsInSection:)`

``` swift
func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int 
```

  - Parameters:
  - value:tableview: A table view object requesting the cell
  - value: section: Seperates the number of rows into sections
  - Returns: The current count of data in the groupData array

### `tableView(_:cellForRowAt:)`

``` swift
func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell 
```

  - Parameters:
  - value:tableview: A table view object requesting the cell
  - value: Indexpath: Represents the path to a specific location
  - Returns: Displays the class name which the user just created to the cell

### `tableView(_:heightForRowAt:)`

``` swift
func tableView(_ tableView: UITableView, heightForRowAt indexPath: IndexPath) -> CGFloat 
```

### `tableView(_:didSelectRowAt:)`

``` swift
func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) 
```

  - Parameters:
  - value:tableview: A table view object requesting the cell
  - value: Indexpath: An index path locating a row in tableView

### `prepare(for:sender:)`

``` swift
override func prepare(for segue: UIStoryboardSegue, sender: Any?) 
```

  - Parameters:
  - value:segue: The segue object containing information about the view controllers involved in the segue.
  - value: sender: The object that initiated the segue.

### `setUpUserDetails()`

Utilizes the currently logged in users UID to retreive their full info from firebase db
Stores this information in a class dedicated to holding the users info.
Retrives and stores firstname, lastname, documentID(firebase reference to this user)

``` swift
func setUpUserDetails() 
```
