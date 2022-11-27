# Frontend

## React

Next.js is built on React, and so the frontend is in React.
React is a powerful, declarative frontend UI library with tons of great Component libraries.
For this project in particular [Mantine.dev](https://mantine.dev) was chosen for its typesafety and modules.
In particular Mantine handled:

- nprogress
- Modals
- Notifications
- Rich Text Editing
- Form
- And much much more

The overall effect is something quite unified and provides strong building blocks for the application.

Mantine also provides some hooks used in the application, notably `useForm`.

## Structure

This is explained in [Project Structure](Project%20Structure.md)

## Data Fetching

All data fetching is done at the page level, meaning that components are "Dumb", as in they only render what they are passed. 
This model works well, however there are issues due to react not having event emitting within it.

However, this means that all calls to `trpc.[insert router].[insert method].useQuery()` are done at the page and passed down to props.
This allows for concurrent network calls, rather than waterfall where calls happen after one component has loaded, and trickle down that way.

