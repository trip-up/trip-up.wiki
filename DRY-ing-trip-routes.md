## getAllTrips
- Get Trips for Anonymous (no user account)
  * _AllTripsForAnonymouse
- Get Trips for valid users
  - Admin role users
    - All trips
    - trips coordinating
    - trips attending
  - User role users
    - All trips
    - trips attending
    - trips coordinating

sequelize query for admins
```js
{
          include: [
            {
              association: 'members',
              attributes: { exclude: ['password'] },
              through: { attributes: [] }
            },
            {
              association: 'organizer',
              attributes: { exclude: ['password'] }
            }
          ]
        }
```
sequelize query for users
```js
{
          include: [
            {
              association: 'members',
              attributes: { exclude: ['password'] },
              through: { attributes: [] }
            },
            {
              association: 'organizer',
              attributes: { exclude: ['password'] }
            }
          ]
        }
```

## getOneTrip
- Admin or Coordinator of trip
- Member on trip
- Member not on trip


  

 