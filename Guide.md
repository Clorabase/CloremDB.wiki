# Clorem database guide
After this guide, I guarantee,  you will never be required to see the documentation of this database. This guide will explain everything step-by-step with examples. So let's begin with the index.

## Table of contents
- [Initializing](#initializing-database)
- [CRUD operations](#crud-operations)
- [Example](#example)
- [Querying data](#quering-database)
- [Preview database](#preview-your-database)

It would be best if you see [JavaDocs]() and acknowledgment first before diving into the guide. Anyway, let's get started.


## Initializing database
To initialize database, call static `getInstance()` method of class `Clorem`. This will initialize the database with the provided name and then return a singleton instance of the class.
**Example:**
```java
Node root = Clorem.getInstance(this,"demoDB").getDatabase();
```
This `getDatabase()` return root node of the database. You can also use `enableEncoding(true)` on the `instance` of the class (Clorabase) to enable data encoding (Base64) in the database (Thin security layer).


## CRUD operations
after being initializing and getting the root node, let's now explore the core part of the database.

#### Create / Update
To create a key-value pair in the current node, use `put()` method. This will update the value if the key already exist.
**Example**:
```java
root.put("key",value);
root.put("key2",value2);
root.put("key3",value3);

root.commit(); // This is important
```
**Note*** : You have to call `commit()` after putting values. Otherwise, no data would be committed to the database. No need to call this every time, just call at the last lifecycle of your activity.


To save an object, pass that object in the `put()` method like **this**:
```
root.put("user1",new User("Rahil",15,true));
root.commit();
```

To create/get a node use, `node()` method. This will return you that new node instance.
**Example**:
```java
Node newNode = root.node("newNode");
newNode.put("key",value);
// ... Operations on this new node.
```
You could also use the **Relative path** of the node in the `node()` method. For example, passing "*newNode/superNode/lastNode*" will return **lastNode**. This way you can get deeply nested nodes without going there one by one.

#### Read
To read a value from the database, first, go into that node & then call `getX()` passing the key of the data. Here x is the data type you want to get.
**Example**:
```java
String string = root.getString("key", null); // returns data from root node
String string = root.node("newNode").getString("key", null); // returns data from "newNode" node
```

#### Delete
Deleting is also as easy as deleting a file using file object. Just call `delete()` method on the node or on the database to delete it respectively.
**Example**:
```java
newNode.delete() // To delete this node & its content.
db.delete() // deletes the whole database.
```


## Example
In this example, we will store a few details of *Contributors*.
```java
Node node = Clorem.getInstance(this, "demoDB").getDatabase().node("contributor");
node.node("Rahil")
        .put("instagram", "@x__coder__x")
        .put("github", "@ErrorxCode")
        .put("website", "xcoder.tk");
node.node("Shubam")
        .put("instagram", "@weshubh")
        .put("github", "@shubhamp98")
        .put("website", "shubhamp98.github.io");
node.node("Anas")
        .put("instagram", "anas.ansari46")
        .put("github", "@anas43950")
        .put("website", "x-code.ml")
        .commit();
```
This will result in a structure like this:-
```JSON
{
  "contributor": {
    "Anas": {
      "github": "@anas43950",
      "website": "x-code.ml",
      "instagram": "anas.ansari46"
    },
    "Shubam": {
      "github": "@shubhamp98",
      "website": "shubhamp98.github.io",
      "instagram": "@weshubh"
    },
    "Rahil": {
      "github": "@ErrorxCode",
      "website": "xcoder.tk",
      "instagram": "@x__coder__x"
    }
  }
}
```

## Quering database
You can also query data from the database as you do in Sqllite. You can run queries on nodes with some conditions. To query, you first need to go on the parent node of the child you wish to Query. For example, if I have to get the name of the user whose username is "weshubh" then, I have to call queries on the "contributor" node.

```java
List<String> list1 = node.query().whereContains("instagram", "shub");
List<String> list2 = node.query().whereGreater("age", 18); // Hypothetical example
```
This will return you a list of nodes names that Satisfy the given condition. In this case, list1 will only contain `Shubam`.

## Preview your database
You can also see the structure of the database in the form of JSON. To get this JSON string, use `getDatabaseAsJson()` method of the database class.
```java
String structure = Clorem.getInstance(this,"demoDB").getDatabaseAsJson();
System.out.println(structure); // Prints the structure as shown above.
```


## That's it.
Now you have mastered the color base. It's time to contribute to this project now.