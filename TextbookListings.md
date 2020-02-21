A TextbookListing is made when a seller puts a textbook up for sale. If its the first time this textbook is being sold, it creates a Textbook document and then a TextbookListing linking the textbook and seller (with the below properties).

**Schema**
* textbook: textbook id
* seller: user
* proposed price: number
* condition: string
* images: list of images

**Routes**
POST `/api/listings`
> asdasdas das dasd asd asd asdsadasdas sadsad asdas d dasdasd