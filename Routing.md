## Controllers

Staart comes with a built-in route generator, so you don't have to manage those messy and every-changing paths. It reads your `./src/controllers` directory and generates routes based on your controller's decorators.

For example, the `./src/controllers/user.ts` file:

```ts
@Controller("user")
export class UserController {
  @Get(":id")
  getUser(req: Request, res: Response) {
    res.json({ userId: req.params.id });
  }
}
```

This will automatically create the route `GET /user/:id` by importing the `UserController` class and adding it as a controller.

## Redirects

To add redirects, simple create a `redirects.yml` file in the `./src` directory, for example:

```yaml
- /hello /about # Redirects example.com/hello to example.com/about
- /ext1 https://google.com # Redirects example.com/ext1 to google.com
```

## Static files

All static files, such as images and HTML/CSS/JS files are served from the `./static` folder.