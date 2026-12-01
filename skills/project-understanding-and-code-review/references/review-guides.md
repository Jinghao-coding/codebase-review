# Review Guides

Choose the guidance that applies to the current change. Ground each finding in the project's own call paths and contracts.

## Design and tests

Use Google's engineering practices to check how the proposed change fits the existing design and whether the tests would catch the failure under review. Check the real entry point and its observable behavior when a test only calls a helper. [What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)

> The test calls the old save function. The admin endpoint now uses the new one. Would this test fail if the new path skipped the permission check?

## Authorization

Use OWASP ASVS for changes that affect which users can perform an action or read an object or field. Follow the actual request and verify where the service checks the current user, the operation, and the target record. [OWASP ASVS V8](https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x17-V8-Authorization.md)

> The list shows records that the user can read. When the detail endpoint loads one by ID, does the service check that the user can read that record?

## State, retries, and cleanup

Use Kubebuilder's controller guidance to check that a controller can continue from the resource's current state and handle repeat events. Apply the same question to workers or other retryable operations when a change persists progress before finishing another step. [Kubebuilder on idempotent reconciliation](https://book.kubebuilder.io/reference/good-practices#why-should-reconciliations-be-idempotent)

> The server saves the subscription. If the client times out waiting for the response and retries the same request, will the server create a second subscription?

## Errors, cancellation, and resources

Use the target language's review guidance and the project's configured tools. For Go changes, read the error and cancellation paths and see where the operation releases resources or its goroutines stop. Staticcheck can point to a concrete misuse, such as deferring `Close` before checking whether a call acquired the resource. [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments#goroutine-lifetimes) · [Staticcheck SA5001](https://staticcheck.dev/docs/checks/#SA5001)

> `client.Do` can return a nil response on error. This line reads `resp.Body` before checking `err`. With a nil response, the function panics before it can return the original error.

## Comments

Keep the comment about the code and tell the author why it matters. Give a scoped suggestion when the reader needs one. A question about a specific condition is useful when the answer would determine whether the code is correct. [How to write code review comments](https://google.github.io/eng-practices/review/reviewer/comments.html)
