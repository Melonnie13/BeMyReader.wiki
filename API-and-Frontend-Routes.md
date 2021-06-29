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
- `/users/vision_impaired/:id` Renders a specific vision-impaired user page
- `/users/sighted/:id` Renders a specific sighted user page

### Recordings routes

- `/users/:id/record/` Renders an audio recorder page 
- `/users/:id/upload/` Renders a recording upload page
- `/users/:id/recording/:id` Renders a specific recording's page. Comments also render on this page.