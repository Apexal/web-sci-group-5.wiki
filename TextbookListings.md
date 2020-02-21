A TextbookListing is made when a seller puts a textbook up for sale. If its the first time this textbook is being sold, it creates a Textbook document and then a TextbookListing linking the textbook and seller (with the below properties).

**Schema**
* textbook: textbook id
* seller: user
* proposed price: number
* condition: string
* images: list of images

## Routes

### GET `/api/listings/:listingId`
> Get a TextbookList from its ID

---

### POST `/api/listings`
> Create a new TextbookListing with the data in the request body. Find a `Textbook` with that ISBN or create it if it doesn't exist.

**Request Body**
```
{
  isbn: string isbn number of textbook,
  condition: string enum ['new', 'very good', 'good', 'fair', 'poor'],
  proposed_price: number (from 0 to 999),
  images: TBD
}
```

---

### PUT `/api/listings/:listingId`
> Replace the TextbookListing with the request body

**Request Body**
```schema of textbook listing without id```

---

### PATCH `/api/listings/:lisitingId`
> Update the specified TextbookListing with id `listingId` with the data in the request body

**Request Body**
```subschema of textbook listing without id```

---

### DELETE `/api/listings/:listingId`
> Delete the TextbookListing (not the Textbook) with ID `listingId`