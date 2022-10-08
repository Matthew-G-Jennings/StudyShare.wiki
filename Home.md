# Types

  - [AddClassViewController](./AddClassViewController):
    Allows the user to select from a list of preexisting classes and join them
  - [AddClassCell](./AddClassCell):
    Definition of a table cell on the add class screen
  - [AddContentViewController](./AddContentViewController):
    Allows a user to add content to a class
  - [AddContentCell](./AddContentCell):
    Defines a cell on the add content screen
  - [AppDelegate](./AppDelegate)
  - [ClassContentViewController](./ClassContentViewController):
    Displays the remote content for a given class
    Allows a user to select and view existing content and provides navigation to allow
    more content to be added
  - [ClassContentCell](./ClassContentCell):
    Defines a table cell on the class content screen.
  - [CreateClassViewController](./CreateClassViewController):
    Allows a user to create a new class, once created the user becomes the first member of that class
    Ensures the format of the properties of a class are consistent and prevents duplicate classes
  - [HelpViewController](./HelpViewController):
    Controls the help screen and ensures the correct text is displayed
  - [HomeViewController](./HomeViewController):
    Home view, displays the users classes in a table allowing them to navigate to see the content in those classes
    Provides navigate to other app functionality
  - [HomeViewCell](./HomeViewCell):
    Defines a cell for the home screen.
  - [LoginViewController](./LoginViewController):
    Allows a user to log in to a pre-existing account
    If the provided credentials are correct, transitions the user to the home screen
  - [MyContentViewController](./MyContentViewController):
    Allows a user to view the content they have created and have stored locally
  - [MyContentCell](./MyContentCell):
    Defines a cell on the my content screen.
  - [SceneDelegate](./SceneDelegate)
  - [ShowTranscriptionViewController](./ShowTranscriptionViewController):
    Displays a transcription, the source of this transcription can be either local or remote
  - [SignUpViewController](./SignUpViewController):
    Allows the user to create a new account, provides fields for this purpose
    On creation if the fields are valid, transtions the user to the home screen
  - [TranscriptionViewController](./TranscriptionViewController):
    Allows the user to create a transcription from audio and save it locally
  - [Utilities](./Utilities)
  - [ViewController](./ViewController):
    Splash screen, displays logo and provides buttons allowing the user to select if they
    want to create a new account or log into an existing one
  - [Constants](./Constants):
    String constants to prevent errors
  - [Constants.Storyboard](./Constants_Storyboard)
  - [Group](./Group):
    Structure used to store the information related to a group.
  - [Help](./Help):
    Struct to hold all the text needed for help screens
  - [User](./User):
    Stores information about the currently logged in user for use throughout the app

# Global Functions

  - [identity(value:​)](./identity\(value_\)):
    Example of SwiftDoc stuff in SWIFT.
  - [two()](./two\(\))
