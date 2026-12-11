# Understanding the Payment Class

A payment class extends `Webkul\Payment\Payment\Payment` and tells the checkout whether the method is offered and where to send the customer. You built one in [Creating Your First Payment Method](./create-your-first-payment-method.md#step-3-create-the-payment-class), at `packages/Webkul/CustomStripePayment/src/Payment/CustomStripePayment.php`. This page covers what the base class gives it, availability, and the redirect flow a real gateway needs.

## What the Base Class Provides

**File:** `packages/Webkul/Payment/src/Payment/Payment.php`

| Member | Purpose |
|---|---|
| `protected $code` | The method code. Not declared on the base class, so **every method must declare it**; `getCode()` returns it and `getConfigData()` builds `sales.payment_methods.{code}.{field}` from it. It is what the order stores in `order_payments.method` |
| `protected $cart` | The current cart, loaded lazily |
| `getRedirectUrl()` | **Abstract.** Where to send the customer after they place the order, or nothing to create the order immediately |
| `isAvailable()` | Whether the method is offered. The base returns the `active` setting |
| `getTitle()`, `getDescription()` | The `title` and `description` settings |
| `getImage()` | The logo URL drawn beside the method at checkout. The base returns the `image` setting; core methods fall back to a bundled asset |
| `getConfigData($field)` | `core()->getConfigData('sales.payment_methods.{code}.{field}')` |
| `setCart()`, `getCart()`, `getCartItems()` | Access to the cart being paid for |
| `getSortOrder()` | The `sort` setting |
| `getAdditionalDetails()` | A `title` and `value` shown on the admin order page, the invoice PDF and the order emails. The base returns the `instructions` setting, or an empty array |

## Availability

`Webkul\Payment\Payment::getPaymentMethods()` resolves every configured class, calls `isAvailable()` and drops the ones that return `false`; the checkout checks the chosen method against that list again when the method is saved and when the order is placed. Override `isAvailable()` when a method should be offered only for some carts. Cash on delivery is the canonical example:

**File:** `packages/Webkul/Payment/src/Payment/CashOnDelivery.php`

```php
/**
 * Is available.
 *
 * @return bool
 */
public function isAvailable()
{
    if (! $this->cart) {
        $this->setCart();
    }

    return $this->getConfigData('active') && $this->cart?->hasOnlyStockableItems();
}
```

A real gateway also stays hidden until its keys are entered. Stripe, Razorpay, PayU, PhonePe and PayGlocal keep their keys in `password` fields and add a credentials check to the parent's `active` check:

**File:** `packages/Webkul/Stripe/src/Payment/Stripe.php`

```php
/**
 * Check if payment method is available.
 *
 * @return bool
 */
public function isAvailable()
{
    return parent::isAvailable()
        && $this->hasValidCredentials();
}
```

`hasValidCredentials()` checks the test keys when the `sandbox` setting is on and the live keys otherwise. Razorpay, PayU, PhonePe and PayGlocal check the currency in their redirect action, not in `isAvailable()`: the method is listed, and an unsupported currency sends the customer back with an error.

## Redirect URL

When the customer places the order, `Shop\Http\Controllers\API\OnepageController::storeOrder()` sends a guest who has to sign in to the sign-in page (`Cart::requiresSignInToCheckout()`), validates the cart, then calls `Payment::getRedirectUrl($cart)`. If the method returns a URL, the response is `{"data": {"redirect": true, "redirect_url": "..."}}` and **no order is created yet**; the storefront sends the browser there. For a Buy Now cart the controller appends a `buy_now` token to that URL, so the gateway's routes act on that cart rather than the shopper's basket (see [The Redirect Flow](#the-redirect-flow)). If it returns nothing, the controller creates the order from the cart and the customer lands on the success page.

Core's PayPal Standard returns its own route:

**File:** `packages/Webkul/Paypal/src/Payment/Standard.php`

```php
/**
 * Return paypal redirect url.
 *
 * @return string
 */
public function getRedirectUrl()
{
    return route('paypal.standard.redirect');
}
```

## The Redirect Flow

A redirecting method owns the return leg. Core's gateways are the best reference: `Webkul\Stripe` (success and cancel returns, and a webhook), `Webkul\Razorpay` (success and cancel returns, and an `order.paid` webhook), `Webkul\Paypal` (Standard: redirect and IPN webhook), `Webkul\PayU` (POST returns and a webhook), `Webkul\PhonePe` (callback and webhook) and `Webkul\PayGlocal` (a signed return token and a settlement webhook). The pieces, as PayPal Standard implements them:

1. **A route file** loaded by your provider (`Routes/web.php` in Stripe, Razorpay, PayU, PayGlocal and PhonePe; `Http/routes.php` in PayPal):

   **File:** `packages/Webkul/Paypal/src/Http/routes.php`

   ```php
   <?php

   use Illuminate\Foundation\Http\Middleware\PreventRequestForgery;
   use Illuminate\Support\Facades\Route;
   use Webkul\Paypal\Http\Controllers\StandardController;

   Route::group(['middleware' => ['web', 'cart.buy_now']], function () {
       Route::prefix('paypal/standard')->group(function () {
           Route::get('/redirect', [StandardController::class, 'redirect'])->name('paypal.standard.redirect');

           Route::get('/success', [StandardController::class, 'success'])->name('paypal.standard.success');

           Route::get('/cancel', [StandardController::class, 'cancel'])->name('paypal.standard.cancel');

           Route::post('/ipn', [StandardController::class, 'ipn'])
               ->withoutMiddleware(PreventRequestForgery::class)
               ->name('paypal.standard.ipn');
       });

       // ...
   });
   ```

   Add the Shop package's `shop` middleware group (theme, locale and currency) if your redirect or return pages render storefront views.

   `cart.buy_now` is `Webkul\Checkout\Http\Middleware\ResolveBuyNowCart`, which the Checkout package aliases from Bagisto 2.5.1. It reads the `buy_now` token from the request and points `Cart` at that Buy Now cart for the request, so every core gateway's route group carries it; give yours the same. A return leg with no other handle on the cart needs the token in its URL too, which PayPal Standard adds with `route('paypal.standard.success', ['buy_now' => Cart::buyNowToken($cart->id)])` when `$cart->is_buy_now`.

2. **A redirect action** that sends the customer to the gateway with the cart totals. Before it does, send a guest who has to sign in back to the checkout, as every core gateway does from Bagisto 2.5.1: when `Cart::requiresSignInToCheckout()` is true, return `redirect()->route('shop.checkout.onepage.index', request()->only('buy_now'))`, and the checkout page sends them on to sign in.

3. **A return action** that creates the order:

   **File:** `packages/Webkul/Paypal/src/Http/Controllers/StandardController.php`

   ```php
   /**
    * Success payment.
    *
    * @return Response
    */
   public function success()
   {
       $cartId = session(self::INTENT_KEY);

       if (! $cartId) {
           return $this->paymentNotStarted();
       }

       return $this->ipnHelper->withOrderLock($cartId, function () use ($cartId) {
           if ($order = $this->orderRepository->findOneWhere(['cart_id' => $cartId])) {
               return $this->orderPlaced($order);
           }

           $cart = Cart::getCart();

           if ($cart?->id !== $cartId) {
               return $this->paymentNotStarted();
           }

           $order = $this->orderRepository->create((new OrderResource($cart))->jsonSerialize());

           Cart::deActivateCart();

           return $this->orderPlaced($order);
       });
   }
   ```

   The redirect action stored the cart's id in the session under `StandardController::INTENT_KEY`, so a return this session never started is turned away. The return and the IPN both run under `Webkul\Paypal\Helpers\Ipn::withOrderLock()`, a cache lock on the cart, and look for an order already placed from it, so whichever arrives second answers with that order instead of placing another. `Webkul\Sales\Transformers\OrderResource` turns the cart into the order payload, and `OrderRepository::create()` dispatches `checkout.order.save.before` and `.after`, which invoicing, notifications and the full page cache listen to. `orderPlaced()` flashes `order_id` and redirects to the success page, which redirects to the cart when `order_id` is missing.

4. **A cancel action** that sends the customer back to the cart with a message.

5. **A webhook** for the customer who never comes back, which places the order itself when none exists for the cart yet. Stripe's, PayU's, PhonePe's and PayGlocal's webhooks do, PayPal Standard's IPN from Bagisto 2.5.1, and Razorpay's `order.paid` webhook from Bagisto 2.5.3. A gateway posts from its own servers, so these routes opt out of CSRF with `->withoutMiddleware(PreventRequestForgery::class)`; PayU's POST return legs do the same, and the application's `bootstrap/app.php` excludes `stripe/*`. On Bagisto 2.4, which runs Laravel 12, PayPal's routes named `VerifyCsrfToken` instead, and `bootstrap/app.php` called `validateCsrfTokens()`.

A method that captures on the client, like PayPal Smart Button, keeps `getRedirectUrl()` empty and completes the payment from JavaScript on the checkout page before the order is placed; the checkout deliberately rejects an order whose method is `paypal_smart_button` through the ordinary path.

## Order Totals

`Cart::collectTotals()` runs before validation and again after a coupon is removed, and dispatches `checkout.cart.collect.totals.before` and `.after`. Read amounts from the cart after that (`$cart->grand_total`, `$cart->base_grand_total`) rather than recomputing them; `OrderResource` copies the same figures onto the order.

## Automatic Invoices

`Webkul\Payment\Listeners\GenerateInvoice` listens to `checkout.order.save.after` and invoices cash-on-delivery and money-transfer orders when their `generate_invoice` setting is on, using their `invoice_status` and `order_status` settings. A gateway invoices once the gateway confirms payment: the Stripe, Razorpay, PayU, PhonePe and PayGlocal controllers each call `InvoiceRepository::create()` from their return action or webhook, and PayPal Standard's `Ipn` helper from the IPN. Each then records the payment with `OrderTransactionRepository::create()`, carrying the invoice's id and the amount paid. From Bagisto 2.5.3, `InvoiceRepository::isSettled()` treats a paid invoice whose transactions cover its total as settled, and the admin can no longer move it back to pending or overdue.

When the admin invoices an order and posts `can_create_transaction`, `Webkul\Admin\Http\Controllers\Sales\InvoiceController::store()` records the transaction with `OrderTransactionRepository::createForInvoice($invoice)`, in the same database transaction as the invoice. On Bagisto 2.5.0 the `Webkul\Admin\Listeners\Invoice` listener did this; from 2.5.1 the invoice `sales.invoice.save.after` carries has no `can_create_transaction` attribute, so a listener that needs it reads `request()->boolean('can_create_transaction')`.

## Additional Details

Override `getAdditionalDetails()` to show something other than the `instructions` setting. Money transfer shows the mailing address:

**File:** `packages/Webkul/Payment/src/Payment/MoneyTransfer.php`

```php
/**
 * Returns payment method additional information.
 *
 * @return array
 */
public function getAdditionalDetails()
{
    if (empty($this->getConfigData('mailing_address'))) {
        return [];
    }

    return [
        'title' => trans('admin::app.configuration.index.sales.payment-methods.mailing-address'),
        'value' => $this->getConfigData('mailing_address'),
    ];
}
```

Only `title` and `value` are read, by the admin order view, the invoice PDF and the order emails. Nothing on the checkout page uses this method.

## Things to Watch

- **Return a URL from `getImage()`.** The checkout draws an image for every method, so a method with no logo and no fallback shows an empty one.
- **Check the currency before sending the customer away.** Core's gateways do it in their redirect action, so an unsupported currency never reaches the gateway.
- **A redirecting method creates the order itself.** No order exists until your return action or webhook creates it from the cart, and invoices it once the gateway confirms payment.
- **Place the order once.** The shopper's return and the webhook can arrive together, and a gateway retries its webhook. Take a cache lock on the cart around the step that places the order, as `Ipn::withOrderLock()` does with `Cache::lock('paypal.standard.order.'.$cartId, self::LOCK_SECONDS)`, and answer with the order already placed for that `cart_id` when there is one.
- **A Buy Now cart is inactive.** `Cart::createBuyNowCart()` creates it with `is_buy_now` set and `is_active` off, so a webhook that refuses an inactive cart has to admit it, as `Ipn` does with `! $cart->is_active && ! $cart->is_buy_now`.
- **Check sign-in before the shopper pays, never after.** Call `Cart::requiresSignInToCheckout()` on the leg that sends the shopper to the gateway, or before you capture. A return or webhook leg leaves it alone, since the money has already moved.
- **Verify every callback.** Routes a gateway posts to opt out of CSRF, so verify the gateway's signature or token, as PayGlocal and Razorpay do, compare the amount and currency with the cart, check the payment went to the store's own account where the gateway says so, as PayPal Standard's IPN compares `receiver_email` and `business` with its `business_account` setting, and never create an order from parameters the browser could have altered.
- **Log without secrets.** Leave API keys and card data out of anything you log.

## Related Pages

- [Testing with Pest](../advanced/testing-with-pest.md#test-benches): `Webkul\Payment\Tests\Concerns\ProvidePaymentHelpers::createCartWithItems($paymentMethod)` builds an addressed customer cart paid by the method you name; the Stripe, Razorpay, PayU, PayGlocal, PhonePe and PayPal test cases use it.
- [Event Listeners](../advanced/event-listeners.md): listen to `checkout.order.save.after` to act on every new order, the way `GenerateInvoice` does.
- [Routes](../package-development/routes.md): loading the route file for a redirect flow; the same chain covers controllers.
- [Product Type Development](../product-type-development/getting-started.md): a custom product type, which also decides whether checkout asks for shipping.
