<div align="center">
  <h1>gomingleDB</h1>
</div>

<p align="center">
  <img src="https://img.shields.io/github/stars/mingledb/gomingledb.svg" alt="Stars Badge"/>
  <img src="https://img.shields.io/github/forks/mingledb/gomingledb.svg" alt="Forks Badge"/>
  <img src="https://img.shields.io/github/issues/mingledb/gomingledb.svg" alt="Issues Badge"/>
  <img src="https://img.shields.io/github/license/mingledb/gomingledb.svg" alt="License Badge"/>
</p>


Go implementation of MingleDB: a lightweight file-based NoSQL engine with schema validation, query operators, auth helpers, and single-file `.mgdb` persistence.

## Overview

`gomingleDB` is built for Go apps that need local embedded storage with a simple API and no external service.

## Installation

```bash
go get github.com/mingledb/gomingleDB
```

## Features

- User authentication helpers (register/login/logout/session checks)
- Schema rules (`required`, `type`, `unique`)
- Query operators (`$gt`, `$gte`, `$lt`, `$lte`, `$eq`, `$ne`, `$in`, `$nin`, `$regex`)
- Single `.mgdb` database file for all collections

## When to use gomingleDB

Choose gomingleDB when:
- You need a lightweight, embedded database with no server required
- You work with flexible/document-style data rather than strict relational tables
- You need cross-language compatibility (create data in Node, read in Python or Go)
- You need built-in authentication with salted password hashing for improved security
- You want simple CRUD operations with MongoDB-style query operators
- You need offline-first capabilities where data localness is critical
- You need session timeout and brute-force protection (lockout after 3 failed attempts)

## Usage

```go
package main

import "github.com/mingledb/gomingleDB"

func main() {
    db := gomingleDB.New("./data") // directory -> ./data/database.mgdb
    // db := gomingleDB.New("./data/app.mgdb") // explicit single-file path

    // 1. Register & login
    _ = db.RegisterUser("admin", "secure123")
    _ = db.Login("admin", "secure123")

    // 2. Define schema
    db.DefineSchema("users", gomingleDB.SchemaDefinition{
        "name":  {Type: "string", Required: true},
        "email": {Type: "string", Required: true, Unique: true},
        "age":   {Type: "number"},
    })

    // 3. Insert
    _ = db.InsertOne("users", map[string]interface{}{
        "name":  "Wayne",
        "email": "wayne@mingle.com",
        "age":   25.0,
    })

    // 4. Read
    all, _ := db.FindAll("users")
    one, _ := db.FindOne("users", map[string]interface{}{"email": "wayne@mingle.com"})
    rangeDocs, _ := db.Find("users", map[string]interface{}{
        "age": map[string]interface{}{"$gte": 18.0, "$lt": 30.0},
    })

    // 5. Update
    db.UpdateOne("users", map[string]interface{}{"name": "Wayne"}, map[string]interface{}{"age": 26.0})

    // 6. Delete
    db.DeleteOne("users", map[string]interface{}{"email": "wayne@mingle.com"})

    // 7. Logout
    db.Logout("admin")
}
```

### Regex Filter Example

```go
re := regexp.MustCompile("(?i)wayne")
docs, _ := db.Find("users", map[string]interface{}{"name": re})
```

## API

- `New(dbPath string) *MingleDB` — accepts directory or `.mgdb` file path
- `Reset() error` — wipe database file and schemas
- `DefineSchema(collection string, schema SchemaDefinition)`
- `RegisterUser(username, password string) error`
- `Login(username, password string) error`
- `IsAuthenticated(username string) bool`
- `Logout(username string)`
- `InsertOne(collection string, doc map[string]interface{}) error`
- `FindAll(collection string) ([]map[string]interface{}, error)`
- `Find(collection string, filter map[string]interface{}) ([]map[string]interface{}, error)`
- `FindOne(collection string, filter map[string]interface{}) (map[string]interface{}, error)`
- `UpdateOne(collection string, query, update map[string]interface{}) (bool, error)`
- `DeleteOne(collection string, query map[string]interface{}) (bool, error)`

## Tests

```bash
go test ./...
```

## Community Standards

- Contribution guide: [`CONTRIBUTING.md`](./CONTRIBUTING.md)
- Code of conduct: [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md)
- Changelog: [`CHANGELOG.md`](./CHANGELOG.md)
- Publishing guide: [`PUBLISH.md`](./PUBLISH.md)
- License: [`LICENSE`](./LICENSE)
- Funding: [`.github/FUNDING.yml`](./.github/FUNDING.yml)
- Bug reports and feature requests: [Issue templates](./.github/ISSUE_TEMPLATE/)
- Pull requests: [PR template](./.github/pull_request_template.md)

## License

MIT
