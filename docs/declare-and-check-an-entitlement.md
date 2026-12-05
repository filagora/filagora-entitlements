---
title: Declare and check an entitlement
weight: 20
description: Declare the entitlement keys your package owns, create their definitions, and ask whether a user holds one.
doc_type: how-to
---

You end up with an entitlement key your package owns, with a definition staff can see and grant, and code that checks it.

## Before you start

- `filagora/filagora-entitlements` installed and its migrations run.
- A package or application with a service provider.

## Steps

1. Declare the key in your service provider's `boot` method:

   ```php
   use Filagora\Entitlements\Registry\Definition;
   use Filagora\Entitlements\Registry\EntitlementRegistry;

   $this->app->make(EntitlementRegistry::class)->define(new Definition(
       'forums.read',
       label: 'Read forums',
       description: 'See forums and read their threads.',
   ));
   ```

   `Definition` also takes `grantable` (default `true`), `requestable` (default `false`) and `sortOrder`. The first two correspond to the toggles of the same names on the definitions screen.

2. Create the definition rows from everything packages have declared:

   ```bash
   php artisan filagora:entitlements:sync
   ```

   The command only creates definitions. One that staff have edited is never overwritten.

3. Check the entitlement where you need it. In a policy, use the trait:

   ```php
   use Filagora\Entitlements\Concerns\AuthorizesWithEntitlements;

   final class ForumPolicy
   {
       use AuthorizesWithEntitlements;

       public function view(User $user): bool
       {
           return $this->allows($user, 'forums.read');
       }
   }
   ```

   The trait gives you `allows()`, `allowsAny()` and `allowsAll()`. Anywhere else, ask the service directly:

   ```php
   app(\Filagora\Entitlements\Services\AuthorizationService::class)->allows($user, 'forums.read');
   ```

## Check it worked

The key appears on the entitlement definitions screen. Grant it to a test user, and `allows()` returns `true` for that user and `false` for another. A wildcard grant such as `forums.*` covers `forums.read`.

## Related

- [Give your first user access](/docs/packages/entitlements/give-your-first-user-access/)
- [Entitlements package reference](/docs/packages/entitlements/)
