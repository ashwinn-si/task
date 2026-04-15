## Objective

Build one of the following projects using JavaScript and browser-based storage or simulation logic. The goal is to demonstrate understanding of:

* State management
* CRUD operations
* Basic authentication handling (where applicable)
* UI updates based on data changes

---

# General Requirements

1. Use plain JavaScript (or a framework if allowed by instructor)
2. Persist data using localStorage (for Project 1 and 2)
3. Maintain clean folder structure
4. Include a README file explaining:

   * Project overview
   * Features
   * How to run the project
5. Push the code to a GitHub repository with meaningful commit messages

---

# Project 1: Todo Application with Authentication

## Description

Develop a multi-user todo application where users can sign up, log in, and manage their personal todo items. Each user's data must be stored separately.

## Functional Requirements

* User registration (username and password)
* User login and logout
* Create, read, update, and delete todo items
* Persist todos per user using localStorage
* Ensure that after login, only the logged-in user's todos are visible

## Data Schema

```
users = [
  {
    id: string,
    username: string,
    password: string,
    todos: [
      {
        id: string,
        text: string,
        completed: boolean
      }
    ]
  }
]

currentUser = string (user id)
```

## Core Features

* Authentication handling (signup/login/logout)
* Todo CRUD operations
* Data persistence using localStorage
* Conditional rendering based on logged-in user

---

# Project 2: Contact Manager Application

## Description

Build a contact management system where users can store and manage personal contacts. Each user maintains their own contact list.

## Functional Requirements

* User registration and login
* Add new contacts
* Edit existing contacts
* Delete contacts
* Search contacts by name
* Persist contacts per user using localStorage

## Data Schema

```
users = [
  {
    id: string,
    username: string,
    password: string,
    contacts: [
      {
        id: string,
        name: string,
        phone: string,
        email: string
      }
    ]
  }
]

currentUser = string (user id)
```

## Core Features

* Authentication system
* Contact CRUD operations
* Search and filtering
* Data persistence using localStorage

---

# Project 3: Load Balancer Simulation

## Description

Design a frontend-based simulation of a load balancer that assigns tasks to available servers. The system should dynamically allocate tasks and update the UI in real time.

## Functional Requirements

* Display multiple servers and their current status (free or busy)
* Allow users to create tasks with execution time
* Maintain a queue of tasks
* Automatically assign tasks to available servers
* Update server and task status in real time

## Data Schema

```
servers = [
  {
    id: string,
    status: "free" | "busy",
    currentTask: string | null
  }
]

tasks = [
  {
    id: string,
    name: string,
    duration: number,
    status: "pending" | "running" | "completed"
  }
]
```

## Core Features

* Task queue management
* Server availability tracking
* Task assignment logic
* Real-time UI updates based on system state


## SUBMISSION LINK
https://docs.google.com/spreadsheets/d/1wMA2b0jwChxBdXKJaiQsSBevm5g2lRjheuu7q7upwAY/edit?gid=0#gid=0
