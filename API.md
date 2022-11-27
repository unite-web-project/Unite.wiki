# API

## tRPC

The API is implemented in [tRPC](https://trpc.io).
tRPC stands for: "Typesafe Remote Procedure Call".
It allows types to be shared from backend to frontend, meaning typesafe API Calls.

If you are unfamiliar with type safety, or why it matters so much to me.
I would encourage you to do some research into it.
Type safety is incredibly important in large-scale applications.

## Zod

[Zod](https://zod.dev) is a type validation library for Typescript.
It provides runtime validation and integrates incredibly well with tRPC.
The API for Zod is pretty easy to understand, and the documentation is quite thorough.

## Example Routing

```ts
import { z } from "zod";

import { router, publicProcedure } from "../trpc";

export const exampleRouter = router({
  hello: publicProcedure
    .input(z.object({ text: z.string().nullish() }).nullish())
    .query(({ input }) => {
      return {
        greeting: `Hello ${input?.text ?? "world"}`,
      };
    }),
  getAll: publicProcedure.query(({ ctx }) => {
    return ctx.prisma.example.findMany();
  }),
});
```

**Procedure** is the term used by tRPC for an endpoint.
Each router is as a POJO (Plain Old Javascript Object) where the values are procedures.
In the example above, we can note that a procedure has some methods on it, notably:

- `.query`
- `.input`
- `.mutation`

Each of these correspond to an important action for our procedures.

### `.input`

This method is used to define the parameters of the route.
All of these are defined in terms of Zod object, as they provide runtime type safety and strong types during development.
An `.input` must be followed by either a `.query` or `.mutation` after it, as it acts the collection of _inputs_ to that operation.

### `.query`

This is operation for something that represents the HTTP `GET` call.
These are operations that return data.
Notice that the function takes two parameters, `ctx` and `input`.
`input` is whatever `.input` is described as, and `ctx` is the router context, which is a set of global values accessible to the procedure.

> A procedure cannot be both a query and a mutation, only one or the other.

Often times a query is simply a call to the Prisma ORM to get something from the database.

### `.mutation`

This operation is for mutating data, that is: inserting, updating, deleting.
This separation from querying is important from a semantic point as it makes the intention clearer, but also syntatically as it does different things from a query.

`.mutation` take the same inputs as `.query`, and can return something too, but its explicit goal is not to query data.

## Working with on the Frontend

tRPC wraps React Query, a powerful library for calling the api.
An example invocation is:

```ts
const { data: callingEntity } = trpc.callingEntity.getCurrent.useQuery();
const { data: placementRequests } =
  trpc.callingEntity.getPlacementRequests.useQuery();
```

To learn more about how querying works, I would recommend reading tRPC's documentation on querying.

## The Router Itself

The main router is created in the `server/_app.ts`.
Here all the sub routers are merged into one large one, and the type of it is declared as well.
This type is important as it is used when declaring the proxy used by the frontend.

Notice that in this file, we also declare the type of the router.
This is important in how tRPC works, as it uses that type to infer API Calls.