## API Routes

### Auth routes 

- GET
    - `api/auth/login`
    - `api/auth/logout`
    - `api/auth/signup`
    - `api/auth/unauthorized`

- POST
    - `api/auth/login`
    - `api/auth/logout`
    - `api/auth/signup`

### Recordings routes

- GET
    - `api/recordings`

- POST
    - `api/recordings`

- DELETE
    - `api/recordings/:id`

### Comments routes

- POST
    - `api/comments`

- PUT
    - `api/comments/:id` 

- DELETE
    - `api/comments/:id`

## Frontend Routes

### Users routes

- `/login` Renders a login form
- `/signup` Renders a signup form
- `/users/:id` Renders a specific user page

### Recordings routes

- `/users/:id/record/` Renders an audio recorder page 
- `/users/:id/upload/` Renders a recording upload page
- `/users/:id/recording/:id` Renders a specific recording's page. Comments also render on this page.