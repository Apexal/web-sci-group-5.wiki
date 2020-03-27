A Textbook represents a, well, textbook. It is separate from a listing of a textbook that a user makes, which means that if multiple people put the same textbook up for sale, there is one `Textbook` document but two `TextbookListing`s. This lets us track the multiple prices that a textbook was sold for.

We can use a ISBN search API to get the info about the book. We can use a barcode reader to get the ISBN.

**Schema**
- title: string
- isbn: string
- author(s): string
- publisher: string
- edition: string
- cover image: URL string
- retail price: number

## Routes

## GET `/api/textbooks`
> Get all textbooks

```
[
	textbook objects
]
```

---

## GET `/api/textbooks/:textbookId`
> Find a Textbook by its ID

**Response**
```
{
    textbook object
}
```

## PATCH `/api/textbooks/:textbookId`
> Update a Textbook by its ID

**Request Body**
- properties of the Textbook document to update

**Response**
```
{
    updated textbook object
}
```

## DELETE `/api/textbooks/:textbookId`
> Delete a Textbook by its ID

**Response**
```
{
    deleted textbook object
}
```

## POST `/api/textbooks/import`
> Return required textbooks along with course information based on CRNs

**Response**
```
{[
    courseName,
    instructor,
    textbook object[]
]}
```