# Why clicking Pay twice can create two orders: idempotency

*ATW Work Lab companion guide · Technology for PMs · Last checked: 11 December 2026*

A payment can succeed on the server while the "success" message never reaches the phone. If the customer taps Pay again and the system isn't built for it, they pay twice. After reading this, you can explain idempotency, ask engineers the right questions, and write acceptance criteria for retries, timeouts and duplicate taps.

## The problem

*Hypothetical:* imagine a customer taps **Pay ₹1,499** in a shopping app. The request reaches the server, the payment goes through and an order is created. On the way back, the mobile network drops. The phone shows a spinner, then "Something went wrong". The customer taps Pay again.

To the server, the second tap is a brand-new request. Unless the system was designed for this, it charges again and creates a second order. As Stripe's documentation puts it, "Restoring connectivity doesn't tell you whether the original request succeeded."

## The idea, explained

**Idempotent** means doing something once or many times has the same intended effect. MDN puts it this way for HTTP: a method is idempotent "if the intended effect on the server of making a single request is the same as the effect of making several identical requests." This is about the *intended* effect, not the reply: MDN notes that a first DELETE may return 200 and later ones 404, and a server may still log every request.

**HTTP methods.** The HTTP standard, RFC 9110, classifies methods. As the IETF draft below summarises it: "Per [RFC9110], the methods OPTIONS, HEAD, GET, PUT and DELETE are idempotent while methods POST and PATCH are not." (RFC 9110 also treats TRACE as idempotent.) Creating a payment or an order is usually a POST (an HTTP request that sends data to create something), so repeating it can repeat the effect unless the server guards against it. In HTTP, "safe" has a narrower meaning: read-only methods such as GET.

**Idempotency keys.** The common fix: the app creates a unique ID for one user intent ("pay for this cart once") and sends it with every attempt. The server remembers the first result for that ID and returns it for repeats instead of doing the work again. Stripe documents this for its API v1:

- The key goes in an `Idempotency-Key` header. All POST requests accept one; GET and DELETE don't need one because they are already idempotent.
- Stripe saves the status code and body of the first request once the endpoint starts executing. Retries with the same key return that saved response, including `500` errors.
- Keys can be up to 255 characters. Stripe suggests V4 UUIDs and warns against sensitive data such as email addresses in keys.
- Keys are removed after they are at least 24 hours old; a reused key after that counts as a new request.
- The same key with different parameters returns an error.

Stripe's API v2 behaves differently (with a 30-day window), so always read your own provider's docs.

**A standard in progress.** The IETF HTTPAPI working group is drafting a general `Idempotency-Key` header. Version 09 (21 November 2026) is still an Internet-Draft, not an RFC. It suggests a `409` when a retry arrives while the original is still processing, a `422` when a key is reused with a different payload, and asks servers to publish how long keys are kept.

## How to apply it

1. **List the risky actions.** Anything that moves money or creates a record: pay, place order, transfer, refund, submit an application.
2. **Ask who creates the key, and when.** Once per user intent, reused on every retry. Stripe advises that across separate calls or app restarts you "generate and persist a key for the operation and supply it to every attempt."
3. **Protect your own backend too.** The payment provider may be idempotent while your own "create order" endpoint is not.
4. **Agree the time window.** How long is a key remembered? Retries must stop before it ends.
5. **Define the unknown-outcome path.** On a timeout, check the payment status instead of showing "Payment failed". Stripe's guidance is to resolve the original outcome before retrying with a new key.
6. **Write it into acceptance criteria** (see below).
7. **Test the ugly paths.** Dropped network, app killed right after the tap, rapid double tap, a replayed request.

## A worked example

*Hypothetical.* Imagine a team building electricity bill payment in a wallet app. The story says only "User can pay the bill." The PM adds:

- Given a bill is ready to pay, when the user taps Pay, then the request carries a unique key for this payment attempt, saved on the device.
- Given the network times out, when the app retries, then it sends the same key and amount.
- Given the server already processed a key, when a retry arrives with that key, then it returns the original result and no second debit or order is created.
- Given the outcome is unknown, when the user reopens the app, then they see "Checking payment status", not "Payment failed".
- Given a key has already been used, when a request arrives with that key and a different amount, then the request is rejected.

QA writes a test for each line, including airplane mode right after the tap.

## Common mistakes

- **"We disabled the button, so we're safe."** It helps with double taps, but not with automatic retries, an app restart, or a request that succeeded while the response was lost.
- **A new key on every retry.** Stripe warns that "A new key can start a second operation."
- **Treating a timeout as a failure.** The payment may have gone through.
- **Personal data in the key.** Use a random ID instead.
- **Forgetting key expiry** when retries or queues can run for a long time.

## Where AI helps, and where it doesn't

An AI assistant is useful for listing failure cases you missed, drafting Given/When/Then criteria, and explaining idempotency to non-technical stakeholders. It can't tell you how your payment provider actually behaves; check the provider's documentation. It can't confirm your system is protected; only tests can. Don't paste production logs or customer payment details into AI tools your organisation hasn't approved.

## Checklist

- [ ] Every money-moving or record-creating action is listed
- [ ] Each one has an idempotency key created once per user intent
- [ ] The key is saved so retries after an app restart reuse it
- [ ] Our own order endpoint is idempotent, not just the payment provider
- [ ] Key retention period is known and retries stop before it
- [ ] Timeouts lead to a status check, not "Payment failed"
- [ ] Same key with a different payload is rejected
- [ ] QA has test cases for double tap, dropped network and app kill

## Related guides

- [User stories](09-user-stories.md)
- [Validating requirements](02-requirements-validation.md)
- [Technical debt](14-technical-debt.md)
- [Claude Code for PMs](15-claude-code-for-pms.md)

## Go deeper

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html): RFC Editor, the HTTP standard; Section 9.2.2 covers idempotent methods.
- [Idempotent](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent): MDN Web Docs, a short definition with a POST example.
- [Idempotent requests](https://docs.stripe.com/api/idempotent_requests): Stripe, how keys are sent, stored, compared and expired.
- [Advanced error handling](https://docs.stripe.com/error-low-level): Stripe, when to retry and what to do when the outcome is unknown.
- [The Idempotency-Key HTTP Header Field (draft 09)](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/09/): IETF Datatracker, the draft standard and its status.
- [Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency): Stripe blog (2017), why networks fail and how keys help.

---
*Part of the ATW Work Lab reel series. Tools and guidance change, so check the sources before you apply this.*
