## Basic example with Insert() and Select()
```Go
package main

import (
	"database/sql"
	"fmt"

	"github.com/adamjedlicka/sqlgo"
	_ "github.com/go-sql-driver/mysql"
)

type User struct {
	ID       sqlgo.String
	UserName sqlgo.String
	Password sqlgo.String
	FName    sqlgo.String `db:"FirstName"`
	LName    sqlgo.String `db:"LastName"`
}

func NewUser(userName, password string) *User {
	u := new(User)
	u.UserName.Set(userName)
	u.Password.Set(password)

	return u
}

func main() {
	db, err := sql.Open("mysql", "root:@/test")
	if err != nil {
		panic(err)
	}

	user1 := NewUser("admin", "admin")
	user2 := NewUser("jedliad1", "asdfghjkl")
	user2.FName.Set("Adam")
	user2.LName.Set("Jedlicka")

	sqlgo.With(db).Insert("Users").
		Columns("ID", "UserName", "Password", "FirstName", "LastName").
		Values("UUID()").
		Data(user1, user2).
		Exec()

	users := []User{}
	table := sqlgo.With(db).Select("Users").Exec()
	table.Scan(&users)

	for _, v := range users {
		fmt.Println(v)
	}
}
```