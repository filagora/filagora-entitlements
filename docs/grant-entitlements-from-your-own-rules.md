---
title: Grant entitlements from your own rules
weight: 30
description: Add grants that live outside the grant tables, or let certain users bypass every check.
doc_type: how-to
---

You end up with entitlements the resolver gives users from your own rules, such as a paid plan, or with a super-user check that bypasses every entitlement.

## Before you start

- `filagora/filagora-entitlements` installed.
- A package or application with a service provider.

## Steps

1. To contribute grants from your own data, implement `GrantSource`. It returns the grants that are active for a user now, each with at least these keys:

   ```php
   use Filagora\Entitlements\Contracts\GrantSource;
   use Illuminate\Database\Eloquent\Model;

   final class PlanGrants implements GrantSource
   {
       public function grantsFor(Model $user): array
       {
           if (! $user->has_paid_plan) {
               return [];
           }

           return [[
               'entitlement_key' => 'forums.attach',
               'source_kind' => 'plan',
               'source_label' => 'Paid plan',
               'source_summary' => 'Included in the paid plan',
               'source_reference' => 'plan:paid',
               'grant_type' => 'plan',
               'reason' => null,
               'starts_at' => null,
               'expires_at' => null,
               'metadata' => [],
           ]];
       }
   }
   ```

   The records must already be filtered to what is active, because the resolver merges them with default and direct grants as they are.

2. Register the source in your service provider's `boot` method:

   ```php
   use Filagora\Entitlements\Registry\EntitlementRegistry;

   $this->app->make(EntitlementRegistry::class)->grantSource(new PlanGrants);
   ```

3. To let certain users hold every entitlement without a stored grant, implement `SuperUserCheck` and bind it. The default bypasses nobody:

   ```php
   use Filagora\Entitlements\Contracts\SuperUserCheck;
   use Illuminate\Database\Eloquent\Model;

   final class RoleSuperUser implements SuperUserCheck
   {
       public function bypasses(Model $user): bool
       {
           return $user->role === 'super_admin';
       }
   }
   ```

   ```php
   $this->app->bind(SuperUserCheck::class, RoleSuperUser::class);
   ```

## Check it worked

Call `explain($user, 'forums.attach')` on `Filagora\Entitlements\Services\EntitlementResolver` for a user who should receive your grant. It says where the entitlement came from, and your source's label appears. For the super-user check, `hasEntitlement()` returns `true` for a bypassing user for any key.

## Related

- [Declare and check an entitlement](/docs/packages/entitlements/declare-and-check-an-entitlement/)
- [Entitlements package reference](/docs/packages/entitlements/)
