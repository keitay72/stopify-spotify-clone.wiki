# Database Schema

## Users

| Attribute Name | Attribute Type | Constraints           |
|:-:             |:-:             |:-:                    |
| id             | integer        | Primary Key, Not Null |
| username       | varchar        | Not Null              |
| email          | varchar        | Not Null              |
| password       | varchar        | Not Null              |
| createdAt      | datetime       | Not Null              |
| updatedAt      | datetime       | Not Null              |

### Model Associations:
* Unique index on `[username, email]`
* Migration `hasMany` `Playlists` association.
* Migration `hasMany` `Likes` association.
* Migration `hasMany` `Follows` association.

***

## Playlists

| Attribute Name | Attribute Type | Constraints           |
|:-:             |:-:             |:-:                    |
| id             | integer        | Primary Key, Not Null |
| title          | varchar        | Not Null              |
| description    | varchar        | Nullable              |
| image          | varchar        | Nullable              |
| userId         | integer        | Foreign Key, Not Null |
| createdAt      | datetime       | Not Null              |
| updatedAt      | datetime       | Not Null              |

### Model Associations:
* `userId` references `Users` table.
* Migration `belongsTo` `Users` association.
***

## Likes

| Attribute Name | Attribute Type | Constraints           |
|:-:             |:-:             |:-:                    |
| id             | integer        | Primary Key, Not Null |
| songUrl        | varchar        | Not Null              |
| userId         | integer        | Foreign Key, Not Null |
| createdAt      | datetime       | Not Null              |
| updatedAt      | datetime       | Not Null              |

### Model Associations:
* `userId` references `Users` table.
* Migration `belongsTo` `Users` association.
***

## Follows

| Attribute Name | Attribute Type | Constraints           |
|:-:             |:-:             |:-:                    |
| id             | integer        | Primary Key, Not Null |
| songUrl        | varchar        | Not Null              |
| userId         | integer        | Foreign Key, Not Null |
| createdAt      | datetime       | Not Null              |
| updatedAt      | datetime       | Not Null              |

### Model Associations:
* `userId` references `Users` table.
* Migration `belongsTo` `Users` association.
***

## Visual Aid
![Schema](https://user-images.githubusercontent.com/70104445/113023930-cb0af600-914b-11eb-9c1e-b18c13b67fde.png)
***