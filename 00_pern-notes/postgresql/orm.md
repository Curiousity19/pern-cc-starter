# ORM

Object-Relational Mapping, help you to write SQL using the object from the languange.

**From:**

```sql
SELECT * FROM 'cars';
```

**To:**

```javascript
const allCars = await db.select().from(cars);
```
