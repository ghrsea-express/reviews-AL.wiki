# Setup
DBMS: MySQL <br>

## File structure
### Root directory:
* knexfile.js - knex config file 

### Database directory:
**Migrations**
* Knex schemas defined for users, products & reviews table

**SeedFunctions**
* Contains .json files with data from [faker.js schema maker](https://json-schema-faker.js.org/#gist/f4ad1818735f0d0babdc1f12b92013f1) 
```
// Sample input for generating 1000 fake reviews (title, text_body & store_name only)
{
  "type": "array",
  "minItems": 1000,
  "maxItems": 1000,
  "items": {
    "title": {
      "type": "string",
      "faker": "lorem.words"
    },
    "text_body": {
      "type": "string",
      "faker": "lorem.paragraph"
    },
    "store_name": {
      "type": "string",
      "faker": "company.companyName"
    }
    
  }
}
```
* Contains helper functions to generate random numbers for reviews table e.g. ratings, date, foreign ids

**Seeds**
* contains functions to seed database with fake data

## Migration & Seeding
**Migration**
* To create files in this directory, run the following code:
```
npm run knex migrate:make <table_name> //e.g. npm run knex migrate:make users
// Note: Sequence matters, read next bullet point
```
* Reviews table have foreign ids in users & products table so it needs to be created last

**Seeding**
* To create files in this directory, run the following code:
```
npm run knex seed:make <table_name> //e.g. npm run knex seed:make addUsers
// Note: Sequence matters - rename file as required 
```
## Seed Database
* Load schema from migration files
```
npm run knex migrate:latest
```
* Load schema.sql (if not using migration schema)
```
mysql -u root < database/schema.sql
```
* Run seed files
```
npm run knex seed:run
```
