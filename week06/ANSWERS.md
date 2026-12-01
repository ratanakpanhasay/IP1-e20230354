# Week 06 — Practice Answers

## Q1. Is DELETE still idempotent if the first request returns 204 and the second returns 404?

Yes, DELETE is still idempotent because repeating the request produces the same final state on the server. Although the HTTP status codes are different, the event remains deleted.

## Q2. Which program blocks the response when CORS is not configured, and why can curl read it?

The web browser blocks JavaScript from accessing the response because the Vue application and API have different origins. curl can read the response because it does not enforce browser CORS restrictions.

## Q3. Who creates EventsService, when, and how many instances are created?

The NestJS dependency injection container creates EventsService during application initialization and injects it into the components that require it. By default, EventsService is a singleton provider, so one instance is shared within the application.

## Q4. Which line refuses booked: 50, and what happens without it?

The `forbidNonWhitelisted: true` option in the ValidationPipe configuration rejects the unauthorized property with a 400 Bad Request response. Without this option, `whitelist: true` silently removes the property before passing the DTO to the controller.

## Q5. Why should the insufficient-seats rule be implemented in BookingsService?

The rule belongs in BookingsService because it is business logic that must be enforced regardless of which client sends the request. Implementing it only in the Vue form would allow clients to bypass the restriction by calling the API directly. Keeping it in the service also makes the logic reusable and easier to test.
