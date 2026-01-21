
# Database Fundamentals – Conceptual Understanding

## 1. Why is db.json not suitable as a database for real projects?

A `db.json` file is a simple file-based storage system and is not suitable for real-world applications because of several limitations.

- **Performance Issues**:  
  Every time you read or write data, the whole file has to be loaded and saved, which gets super slow as your data piles up.

- **Scalability Problems**:  
  It just can't keep up with huge amounts of data or lots of people trying to access it all at once.

- **Reliability Concerns**:  
  There's a real chance of data getting messed up if multiple changes happen simultaneously or if something crashes during an update.

Because of these issues, `db.json` is suitable only for learning, testing, or small demo projects, not production systems.

---

## 2. Ideal Characteristics of a Database System

A good database system provides much more than just data storage. Some important characteristics are:

- **Performance**:  
  It should zip through data tasks quickly, even when dealing with massive amounts of info.

- **Concurrency**:  
  Multiple users should be able to read and write data at the same time without stepping on each other's toes.

- **Reliability**:  
  Your data stays safe, even if the system crashes or the power goes out.

- **Data Integrity**:  
  It keeps everything accurate and consistent with built-in rules and checks.

- **Scalability**:  
  It grows with your needs, handling more data and users without slowing down much.

- **Fault Tolerance**:  
  The system bounces back from failures on its own, losing as little data as possible.

---

## 3. Types of Databases and Their Use Cases

Databases are mainly classified into two types:

### 1. Relational Databases (SQL)
Relational databases store data in tables with rows and columns and use SQL for queries.

**Examples**: MySQL, PostgreSQL, Oracle

**Use Cases**:
- Banking systems
- E-commerce applications
- Student management systems

These are best when data has a fixed structure and strong relationships.

---

### 2. Non-Relational Databases (NoSQL)
NoSQL databases store data in flexible formats like documents, key-value pairs, or graphs.

**Examples**: MongoDB, Redis, Firebase

**Use Cases**:
- Real-time chat applications
- Social media platforms
- Big data and analytics systems

These are suitable for applications requiring high scalability and flexible schemas.