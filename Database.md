SQLite in django

# Schema:
 
### User:
* Email (PK)
* Name
* Username
* Password (Hashed)
* Phone number
* {Address OR area}
* Height
* Weight
* Gender
* Age
* Skill level
* Position?
* Missed Games

### Game:
* Game ID (PK)
* Court ID (FK -- Court)
* Date
* Time
* Skill Level

### Plays:
* Email (PK) (FK – User)
* Court ID (PK) (FK – Game)

### Court:
* Court ID (PK)
* Park ID (FK -- Park)
* Court Number (if available)

### Game_Court:
* Game ID (FK – Game)
* Court ID (FK – Court)

### Park:
* Park ID
* Name
* {Address}
* Hours

### Located:
* Court ID (FK – Court)
* Park ID (FK – Park)
