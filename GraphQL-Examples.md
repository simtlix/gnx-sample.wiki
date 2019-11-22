# Query
## Individual Object
```graphql
query {
  book(id: "5dd7190490022b3d132842f8"){
    name,
    pages,
    author {
      name
    },
    ISBN {
      country
      number
    }
  }
}
```
## List Objects
```graphql
query {
  books{
    name
  }
}
```
# Mutation
## Add Object
```graphql
mutation {
  addbook(input: {name: "test", pages: 450}) {
    name,
    pages
  }
}
```