# Database Schema

![Screenshot 2023-10-02 at 5 59 35 PM](https://github.com/dhyum9/TeaHarmony/assets/116237655/ea568707-eefa-4f45-909e-784bcf4c9662)

# Backend Routes

## Users

```GET /api/users/```
* Returns the information for all users

```GET /api/users/:id```
* Returns the information for one user

## Sessions

```GET /api/auth/```
* Returns the information for the logged in user

```POST /api/auth/login```
* Logs in a user

```GET /api/auth/logout```
* Logs out a user

```POST /api/auth/signup```
* Signs a new user up

## Teas

```GET /api/teas/```
* Returns the information for all teas

```GET /api/teas/:id```
* Returns the information for one tea

```GET /api/teas/current```
* Returns the information for all teas owned by the logged in user

```POST /api/teas/```
* Creates a new tea

```PUT /api/teas/:id```
* Updates a tea

```DELETE /api/teas/:id```
* Deletes a tea