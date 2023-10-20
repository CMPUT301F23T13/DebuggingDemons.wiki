# Item

### ItemActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Display the information of all items | ItemStorageController |
| Display a button that allows the user to create an item | ItemAddActivity |
| Display a button that allows the user to edit the information of an item | ItemEditActivity |
| Display a button that allows the user to delete an item |   |

### ItemAddActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allow creating a new Item with a date of purchase or acquisition, brief description, make, model, serial number (if applicable), estimated value, comment, photos, and tags |   |
| Validate the information provided of the item |   |
| If validate successfully, sent the new item information to the ItemStorageController  | ItemStorageController |

### ItemEditActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Display information stored in Items taken from ItemStorageActivity (by using ItemStorageController)  | ItemStorageController  |
| Allow editing the information displayed | Item |
| Validate any changes made to the item's information |   |
| Update new information if successfully changed and send the information to ItemStorageController | ItemStorageController |

### ItemStorageActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Store each item’s date of purchase or acquisition, brief description, make, model, serial number (if applicable), estimated value, comment, photos and tags | ItemStorageController  |

### ItemStorageController
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Store all items’ information contained in ItemDB  | ItemDB  |
| Get all item’s information in ItemStorageActivity  | ItemStorageActivity  |
| Tell ItemDB to remove an item’s information  | ItemDB  |
| Tell ItemDB to update an item’s information | ItemDB |
| Tell ItemDB to delete an item | ItemDB |
| Tell Item class to update an item’s information |  |

### ItemDB
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Create a new item with a date of purchase or acquisition, brief description, make, model, serial number (if applicable), estimated value, comment, photos, and tags | ItemDBConnector  |
| Read the information of an item stored in Firebase Firestore database | ItemDBConnector  |
| Update the information of an item stored in Firebase Firestore database  | ItemDBConnector  |
| Delete an item stored in Firebase Firestore database | ItemDBConnector  |

### ItemDBConnector
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Connect to the Firebase Firestore database  | ItemDB  |


### Item
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Keeps a date of purchase or acquisition of the item |   |
| Keeps a brief description of the item |   |
| Keeps a make of the item |   |
| Keeps a model of the item |   |
| Keeps a serial number of the item (if applicable) |   |
| Keeps an estimated value of the item |   |
| Keeps a comment of the item |   |
| Keeps one or more photos of the item | PhotographStorageController  | 
| Keeps one or more tags of the item | TagStorageController  |
# ItemList

### ListActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Display the list of Items  | ListDB  |
| Allow the user to go to the ItemAddActivity  | ItemAddActivity  |
| Allow the user to go to the ItemEditActivity | ItemEditActivity  |
| Take input from the user that indicates deleting an Item  | ListDB  |
| Allow the user to go to the ListFilterActivity  | ListFilterActivity  |
| Allow the user to select one or multiple Items then go to the TagActivity  | TagActivity  |

### ListDB
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Add an Item to the Firebase Firestore database  | ListDBConnector  |
| Edit/Delete an Item in the Firebase Firestore database  | ListDBConnector  |
| Get Item data from the Firebase Firestore database  | ListDBConnector  |

### ListDBConnector
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Connect to the Firebase Firestore database  | ListDB  |

### ListProperties
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Display the total estimated value of all the Items  | Item  |

### ListSort
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Take input from the user that indicates sorting the list of Items by a given field  | Item  |

### ListFilterActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Receive user input for filtering Items  | Item  |

# Tag

### TagActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Display the list of Tags  | TagStorageController  |
| Allow the user to select one or multiple Tags to assign to one or multiple Items  | ListActivity  |
| Allow the user to go to the TagAddActivity  | ItemAddActivity  |

### TagAddActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Take input from the user that indicates adding a new Tag  | TagStorageController  |

### TagStorageController
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Get all tags the user added  | TagDB  |
| Tell TagDB to add one or more tags | TagDB  |
| Tell TagDB to delete one or more tags | TagDB |

### TagDB
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Add a Tag to the Firebase Firestore database  | TagDBConnector  |
| Get Tag data from the Firebase Firestore database  | TagDBConnector  |

### TagDBConnector
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Connect to the Firebase Firestore database  | TagDB  |

### Tag
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Keep the name of the Tag  |   |

# Camera

### CameraActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Display camera screen (shows in-app camera )| |
| Contains button to take a picture |  |
| Button to retake image |  |
| Button to save image | PhotographAddActivity |
| Button to scan image for serial number/barcode| [ScanningActivity] |

[] = Placeholder collaborator; may change

# Photograph

### PhotographActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Displays list of images belonging to an item | ItemStorageActivity, PhotographDB |
| Display button to delete image(s) | PhotographStorageController  |


### PhotographAddActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Adding of a photograph that is saved by user | Photograph, PhotographStorageController |

### PhotographDB
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Stores photographs under an item  | ItemDB |
| Deals with adding/deleting photos from database | PhotographAddActivity  |
| Gets photograph information from database | PhotographDBConnector |

### PhotographStorageController
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Deals with storing of photographs in database  | PhotographDB |
| Gets photograph information from database | PhotographDBConnector |
| Tell PhotographDB to delete photograph | PhotographActivity  |
| Tell PhotographDB to add photograph | PhotographDB |
| Tell item that a photo has been added | ItemStorageController |
| Tell item that a photo has been deleted | ItemStorageController

### PhotographDBConnector
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Connects to the Firebase Firestore database | PhotographDB  |

### Photograph
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Stores saved image  | |
| Keeps image name |   |


# Scanning

### ScanningActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Identify serial number from an image  | PhotographDB  |
| Identify product barcode from an image and retrieve associated product information  | PhotographDB  |
| Assign data from scanned serial number or product barcode to an Item  | ItemDB  |

# Profile

### ProfileActivity
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allow the user to create a unique username  |   |
| Validate the information provided for username  |   |
| If validate successfully, sent the username information to ProfileDB  | ProfileDB  |
| Match all the information of user’s items created before | ProfileDB  |

### ProfileDB
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allow the user to create a unique username in the Firebase Firestore database  | ProfileDBConnector  |
| Read items belong to the user in the Firebase Firestore database |   |

### ProfileDBConnector
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Connect to the Firebase Firestore database | ProfileDB |