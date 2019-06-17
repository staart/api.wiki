Controllers are used for routes in Staart.

To create a new controller, for example for books, create a file `books.ts` in the `./src/controllers` folder. Then, create a new controller in that file, following the template from other controllers:

```ts
@Controller("books")
export class BooksController {
  @Get(":id")
  getBook(req: Request, res: Response) {
    const bookId = res.params.id;
    res.json({ bookId });
  }
}
```

You can also add middleware to a controller. For example, for authenticated endpoints, you can import `authHandler`. This means that only users with a valid token or API key can access this endpoint:

```ts
import { authHandler } from "../helpers/middleware";

@Controller("books")
@ClassMiddleware(authHandler)
export class BooksController {
  @Get(":id")
  getBook(req: Request, res: Response) {
    const bookId = res.params.id;
    res.json({ bookId });
  }
}
```

It is recommended to write asynchronous functions in controllers when performing Promise-based activities (like database queries). For this, `asyncHandler` is used:

```ts
import { authHandler } from "../helpers/middleware";
import asyncHandler from "express-async-handler";

@Controller("books")
@ClassMiddleware(authHandler)
@ClassWrapper(asyncHandler)
export class AdminController {
  @Get(":id")
  async getBook(req: Request, res: Response) {
    const bookId = res.locals.token.id;
    if (!bookId === "not-allowed") throw new Error("Not allowed!");
    res.json(await getBookInfo(bookId)); // Your async function
  }
}
```

You can use the `@Wrapper()` and `@Middleware()` decorators instead of their `Class` versions to add them to a single route function. More information about decorators is available in the [Overnight.js documentation](https://github.com/seanpmaxwell/overnight).
