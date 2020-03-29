Commit messages must follow the following pattern:

```
<type>(<scope>): <topic>
```
#### Example:
```
feat(UserLogin): add the persistence data in the User Login
fix: ajusts all bugs on User persistence
```

### 🥇 Type:

The Type refers to what type of commit it is, whether they are...

- ```feat```: New features or new Tests
- ```fix```: Bug fixing or testing
- ```refactor```: Code improvement or Business Rule increase
- ```remove```: Remove code

### 📖 Scope:

The Scope must serve to reference a Functionality, Document or Architecture, ex: ```UserLogin, README, Order...```.

Must be written in [American English](https://www.inglesnapontadalingua.com.br/2011/05/o-ingles-americano-tambem-tem-forma.html), exception of cases where reference is made to some external Technology or Api in another language.

Must be written following the pattern [CamelCase](http://java-hunters.blogspot.com/2014/12/o-padrao-camelcase.html) in its writing, except in cases where several files and functionalities are modified.

### 🎞 Topic:

Subject should also be written in American English, as well as the Scope, and should not have any accents in your writing.

The subject should briefly and clearly summarize what was done, modified or removed in the commit.
