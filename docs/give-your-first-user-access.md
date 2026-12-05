---
title: Give your first user access
weight: 10
description: After installing, grant one user a wildcard entitlement so they can open the dashboard screens and grant access to everyone else.
doc_type: how-to
---

You end up with one user who can open every Filagora screen in the dashboard, and from there grant access to other people.

## Before you start

- `filagora/filagora-entitlements` is installed, its migrations have run, and the plugin is registered on your Filament panel.
- You have run `php artisan filagora:entitlements:sync`, so the definitions exist.
- You can run `php artisan tinker` on the server or in your local environment.

Every screen is denied until a user holds the entitlement that opens it. Nobody holds one yet, so the first grant has to be made in code.

## Steps

1. Find the user who should become the first administrator, and grant them the wildcard `filagora.*`, which covers every entitlement the Filagora packages define:

   ```bash
   php artisan tinker
   ```

   ```php
   use Filagora\Entitlements\Models\UserEntitlementGrant;

   $user = \App\Models\User::where('email', 'you@example.com')->firstOrFail();

   UserEntitlementGrant::create([
       'user_id' => $user->getKey(),
       'entitlement_key' => 'filagora.*',
       'grant_type' => 'manual',
       'reason' => 'First administrator',
   ]);
   ```

   Use your own user model if it is not `App\Models\User`.

2. Sign in to the dashboard as that user and open the entitlement screens. Grant everyone else what they need there: a narrower key for each person, or a default grant for a whole audience.

3. If you want fewer people to hold a wildcard, replace the first user's grant with the specific keys they need, once the others are in place.

## Check it worked

The user can open the entitlement definitions and user grants screens. From code:

```php
$user->hasEntitlement('filagora.entitlements.manage'); // true
```

`hasEntitlement()` is available when your user model uses `Filagora\Entitlements\Concerns\HasEntitlements`.

## Related

- [Declare and check an entitlement](/docs/packages/entitlements/declare-and-check-an-entitlement/)
- [Grant entitlements from your own rules](/docs/packages/entitlements/grant-entitlements-from-your-own-rules/)
- [Access control](/docs/concepts/access-control/)
