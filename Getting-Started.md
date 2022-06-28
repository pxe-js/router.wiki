# Router
Router is a middleware to handle specific endpoints of the web application.

```ts
import Router from "@pxe/router";

const rootHandler = new Router();

// Add middleware ()
rootHandler.use(async (ctx, next) => {
    ctx.response.body = "User ID: ";
    await next();
});

// Add route handler at path / -> handle http://localhost:3000/
rootHandler.handle("/", {
    // Handle GET method
    async get(ctx) {
        ctx.response.body += 9;
    }
});
```