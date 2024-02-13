## API’s:

getUserByPhoneNumber --> Get User by Phone Number

getUserByName --> Get User by Name

registerUser --> User registration

Search (Top N results with matching prefix) --> Search users by prefix.


## Actors:

Users —> Create, Update, View, Delete


## Classes:

### User Class:

* id: String (Primary key)
* Phone No: String;
* Name: String;
* Address: String;
* Country: String;
* Country Code: Number(4)
* CreatedAt: Date;
* CreatedBy: String;
* UpdatedAt: Date;
* UpdatedBy: String;


### Report Class:

* id: string;
* phoneNo: String;
* reason: String;
* CreatedAt: Date;
* CreatedBy: String;

### Spam Class:

* id: string;
* Phone No: string;
* CreatedAt: Date;
* CreatedBy: String;
