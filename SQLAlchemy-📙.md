## SQLAlchemy 📙

SQLAlchemy is the Python SQL toolkit and Object Relational Mapper that gives application developers the full power and flexibility of SQL.

In the Flask API project I use this library for working with MySql database, at the first we need to install this library with `pip`

```sh
pip install Flask-SQLAlchemy   ## This is a python library for working with SQLAlchemy in flask applications
pip install SQLAlchemy         ## We need this library for exception handling
pip install PyMySQL            ## This library is a database interface/connector for all SQL databases
```

### Connecting sqlAlchemy to the flask application

```py
from flask_sqlalchemy import SQLAlchemy
from flask import Flask

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = "mysql+<database connector>://<your database username>:<your databse password>@<databse host>/<databse name>" ## E.g : "mysql+pymysql://root:testtset@localhost/arvan"
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False ## If set to True (the default) Flask-SQLAlchemy will track modifications of objects and emit signals. This requires extra memory and can be disabled if not needed.
db = SQLAlchemy(app)

```

Checking database connection before implementing table structure

```py
try:
    db.engine.execute("select 1")
except Exception as e:
    print(e)
    exitCode("DB Error")

```

For creating a new table we need to create a class that extends db.Model (base table structure)<br>
We can change the table name with **\_\_tablename\_\_** property <br>
Now we need some columns for app, it's so easy, you just call **db.Column()** function with your parameter then you have an column, after creating columns we must set this variables in constructor **\_\_init\_\_**()<br>

```py
class PhoneNumber(db.Model):
    __tablename__ = '_phoneNumbers'
    id = db.Column("id", db.Integer, primary_key=True)
    name = db.Column("name", db.String(100), nullable=False)
    phone = db.Column("phonenumber", db.String(100),unique=True, nullable=False)
    desc = db.Column("description", db.String(100),unique=False, nullable=False)

    def __init__(self, name: str, phone: str, desc: str = "Empty"):
        self.name = name
        self.phone = phone
        self.desc = desc

```

## SELECT

```py
existingId = PhoneNumber.query.filter(PhoneNumber.id == numberId) + .first() | .all() | ...
```

## INSERT

```py
newNumber = PhoneNumber(<name>, <phone>, <desc>)
db.session.add(newNumber)
.
.
.
db.session.commit()
```

## UPDATE

```py
existingId = PhoneNumber.query.filter(PhoneNumber.id == numberId).first()
existingId.name = request.json["name"]
existingId.phone = request.json["phone"]
existingId.desc  = request.json["description"]
db.session.commit()
```

## DELETE

```py
PhoneNumber.query.filter(PhoneNumber.id == numberId).delete()
db.session.commit()
```

## GOOD LUCK
