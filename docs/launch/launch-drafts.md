# Admin Deposit Payment launch drafts

These drafts are prepared for the proposed `v1.0.1` metadata and documentation
release. Review them after the release URL and website deployment are live.

## Canonical links

- Guide: <https://www.williamjameswright.co.uk/magento-modules/admin-deposit-payments>
- Source: <https://github.com/will-wright1/magento-deposit-payments>
- Distribution: <https://packagist.org/packages/deposit-payments/module-admin-deposit>
- Registration: <https://www.williamjameswright.co.uk/magento-modules?module=admin-deposit-payments@1.0.1#register-modules>
- Direct support: <https://www.williamjameswright.co.uk/magento-modules?purpose=support&module=admin-deposit-payments@1.0.1#register-modules>

## LinkedIn draft

Taking a deposit for a telephone, trade or assisted-sale order should not mean
losing sight of the order's full value.

Magento 2 Admin Deposit Payment lets an administrator enter the amount already
received while creating an order. The order retains its original grand total,
stores both the deposit and balance due, and moves to the processing state.

It is an admin-only, offline recording method: no storefront checkout option,
gateway call or card handling. The MIT-licensed module installs through
Composer and is available on Packagist.

Guide and setup:
<https://www.williamjameswright.co.uk/magento-modules/admin-deposit-payments?utm_source=linkedin&utm_medium=social&utm_campaign=admin_deposit_v1_0_1>

#Magento #AdobeCommerce #ecommerce #opensource

## Magento community draft

**Open-source module: record deposits on Magento Admin orders without changing
the grand total**

I have published an MIT-licensed Magento 2 module for assisted-sales workflows
where a customer pays an initial deposit outside Magento. During Admin order
creation, staff select Deposit payment and enter the amount received. The
module stores the deposit and remaining balance separately, preserves the full
order total and puts the order into processing.

It deliberately does not create an invoice, alter `total_paid`, call a gateway
or appear in storefront checkout. I would particularly value feedback from
stores with multi-currency orders or custom sales workflows.

Setup and limitations:
<https://www.williamjameswright.co.uk/magento-modules/admin-deposit-payments?utm_source=magento_community&utm_medium=community&utm_campaign=admin_deposit_v1_0_1>

Source:
<https://github.com/will-wright1/magento-deposit-payments?utm_source=magento_community&utm_medium=community&utm_campaign=admin_deposit_v1_0_1>

## Tutorial outline

**Working title:** Record an offline deposit on a Magento 2 Admin order

1. Explain the assisted-sales problem and why overwriting the grand total is unsafe.
2. Show the £1,000 order / £250 deposit / £750 balance example.
3. Install the module from Packagist and run Magento setup commands.
4. Enable and inspect the Admin-only payment method configuration.
5. Create a sample order and explain the deposit validation.
6. Inspect the order view, grid columns and processing state.
7. Explain why `total_paid` and invoices are intentionally untouched.
8. Cover base currency calculation, staging checks and extension compatibility.
9. Point readers to public issues and the optional shared registration/support flow.

Use this tagged guide link:
<https://www.williamjameswright.co.uk/magento-modules/admin-deposit-payments?utm_source=tutorial&utm_medium=content&utm_campaign=admin_deposit_v1_0_1>

## Measurement suggestions

- Preparation baseline on 29 November 2026: Packagist reports 0 downloads and 0 public dependents. Treat downloads as package activity, not proof of a production installation.
- Compare Packagist download activity before launch, after 7 days and after 30 days.
- Review GitHub traffic, stars, clones and issue quality over the same windows.
- Track `module_registration_completed` and `module_support_requested` events by module slug; never treat registration as an activation requirement.
- Report completed registrations, direct-support requests and sales/contact enquiries as separate outcomes.
- Preserve UTM source, medium and campaign in aggregate analytics for the guide page.
- Record support themes and compatibility reports without customer or payment data.
- Use public dependents and community replies as directional evidence, not an install count.

## Proposed GitHub About metadata

- Description: `Magento 2 admin-only deposit payment method that preserves the full order total and records the deposit and balance due.`
- Website: `https://www.williamjameswright.co.uk/magento-modules/admin-deposit-payments`
- Topics: `magento2`, `adobe-commerce`, `magento-module`, `payment-method`, `deposit-payments`, `admin-orders`, `composer-package`, `php`

## Release checklist

- Target patch release: `v1.0.1`.
- Review and commit the module changes.
- Review and deploy the prepared website catalogue changes.
- Apply the proposed GitHub About metadata.
- Tag and publish `v1.0.1`; confirm Packagist ingests the tag and new metadata.
- Replace `[Unreleased]` with `[1.0.1]` and its release date in the final release commit if that is part of the project's release convention.
- Re-check the Composer install command in a clean Magento staging installation.
- Publish promotional copy only after the guide, GitHub release and Packagist version are live.
