# Project Structure

The project is organized similar to a monorepo - in that all the code is within one large repository.
The project has the following folder structure:

```
unite
 LICENSE                           -- BSD 2-Clause
 next.config.mjs
 package.json
 tsconfig.json
 .env
 | prisma
    | migrations
    schema.prisma                  -- Database Model (using Prisma)
 | public                          -- Static Assets
 | src
    | components
       | ui                        -- Universal UI Components
       | form                      -- Universal Form Components
    | env                          -- This is the runtime validation for Environment Variables
    | features                     -- All feature related development
    | hooks                        -- Universal React Hooks
    | layouts                      -- Layouts for the different Pages (Candidate, Calling Entity, etc.)
    | lib                          -- Extra Library-esque code
    | pages                        -- All Unite Pages (Views)
       | api
          | auth
             [...nextauth].ts      -- NextAuth API Routes
          | trpc
             [trpc].ts             -- tRPC Router initialized as an API Endpoint
    | server                       -- tRPC Router declaration
    | services                     -- Third Party Integrations
    | styles                       -- CSS Files
    | types                        -- type (re)declarations
    | utils                        -- Utility Definitions
```

## `schema.prisma`

This file represents the entire database.
Prisma is an ORM for Node.js, which Next runs on.
The folder in the same directory - Migrations - represents the needed SQL to run to fully set up a database for Unite.

<!-- TODO: Insert Model Picture Here -->

## Features

Features is an incredibly important directory.
Within it lies all the code related to features of Unite, such as:

- Calling Entity Creation
- Candidate Creation
- Placement Request Creation
- Placement Request Deletion
- Candidate Deletion

Each of these is set up with the following structure:

```
| <model name>
   | <feature>
      | hooks              -- React hooks used for the given feature
      | components         -- React Components used for the given feature
      | lib                -- Library Code for the given feature
      index.ts             -- Barrel for importing the given feature
```

Each Feature should have a `index.ts` file, which should export all the allowed parts of this feature.
In this way we can view the `index.ts` as the interface specification for the feature.

## Pages

Pages is a Next convention used for file-based routing.
The current structure is a directory for all things related to a specific view.
Currently that means there is a directory for:

- Candidates
- Calling Entities
- Districts
- Universities

The needed pages for each directory depend on what each view needs to see.
For example, Calling Entities can create placement request, so there is a page for doing that.
However, candidates cannot, so there is no page for them to interact with this.

## Layouts

These represent common layouts for each view in the pages directory.
As of now, there is one for:

- Candidates
- Calling Entities
- Home Pages

All Layouts should take children as a prop.

Here is an example layout:

```ts
import type { ReactNode } from "react";
import { AppShell } from "@mantine/core";
import { UniteHeader } from "@components/ui/UniteHeader";

interface HomeLayoutProps {
  children: ReactNode;
}
export function HomeLayout({ children }: HomeLayoutProps) {
  return (
    <>
      <AppShell padding={0} header={<UniteHeader />}>
        {children}
      </AppShell>
    </>
  );
}
```

## Hooks

This directory is for application-wide React Hooks.
For more details on hooks check other [documentation](https://reactjs.org/docs/hooks-intro.html).

## Lib

This directory contains library code.
The difference between this compared to Services and Utils is the purpose.
Services is explicitly for incorporating third-party libraries.
Utils is for small code that is used across the project.
Lib is for custom code that is larger than just a simple function.
For example, there currently resides a notify method that wraps async functions.

## Server

This directory contains all the tRPC code used for endpoints in the application.
As of now the layout is closer to that of a REST API, as that is where my experience lies before this.
The structure of each router is explained in the API section.

## Types

This file is used for global file declarations, that is `.d.ts` files.
The current file in there add the OAuth ID as part of what NextAuth returns.
