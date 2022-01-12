# Front End Routes

# Navbar
A navbar is displayed across all pages of the app, and contains links to:
* ```GET /users```
* ```GET /```
* ```GET /users/signup```
* ```GET /users/login```
* ```GET /users/logout```
* ```GET /posts```

# ```/users/login```
This page displays a log in form

Route to page:
* ```GET /users/login```

Routes from page:
* ```POST /users/login```

# ```/users/signup```
This page displays a sign up form

Route to page:
* ```GET /users/signup```

Routes from page:
* ```POST /users/signup```

# ```/users```
This page displays a table of all users

Route to page:
* ```GET /users```

# ```/```
This is the app's splash page with info about the app

Route to page:
* ```GET /```

# ```/posts```
This page displays all posts

Route to page:
* ```GET /posts```

Routes from page:
* ```GET /posts/new```
* ```DELETE /posts/:id```
* ```GET /posts/:id/edit```

# ```/posts/new```
This page displays a form for creating a new post

Route to page:
* ```GET /posts/new```

Routes from page:
* ```POST /posts```

# ```/posts/:id/edit```
This page displays a form for editing a post

Route to page:
* ```GET /posts/:id/edit```

Routes from page:
* ```POST /posts/:id/edit```