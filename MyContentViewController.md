# MyContentViewController

Allows a user to view the content they have created and have stored locally

``` swift
class MyContentViewController: UIViewController 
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

Retreives a list of files stored locally within the apps documents directory.

``` swift
func getFileNames() 
```

### `backTapped(_:)`

``` swift
@IBAction func backTapped(_ sender: Any) 
```

### `prepare(for:sender:)`

``` swift
override func prepare(for segue: UIStoryboardSegue, sender: Any?) 
```

  - Parameters:
  - value:segue: The segue object containing information about the view controllers involved in the segue.
  - value: sender: The object that initiated the segue.

### `tableView(_:didSelectRowAt:)`

``` swift
func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) 
```

### `tableView(_:heightForRowAt:)`

``` swift
func tableView(_ tableView: UITableView, heightForRowAt indexPath: IndexPath) -> CGFloat 
```

### `tableView(_:numberOfRowsInSection:)`

``` swift
func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int 
```

### `tableView(_:cellForRowAt:)`

``` swift
func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell 
```
