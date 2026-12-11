# Upgrade Guide

Bagisto is a complete Laravel application, not a package inside one. Upgrading means bringing your copy of the application files up to the new release, reconciling the files you changed, installing the new dependencies and running the migrations. The Bagisto repository keeps the full procedure and every breaking change in `UPGRADE.md`; this page tells you which copy to read, what to prepare, and which changes reach your own packages and themes.

::: tip Full Upgrade Procedure
Follow [`UPGRADE.md`](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md) to upgrade from 2.4 to 2.5, or from one 2.5 release to the next. It has the commands, the configuration files to bring across, and the code changes for each breaking change.
:::

## Which Document to Read

Each `UPGRADE.md` covers one release line, with a section for each release on it. From an older release, work through them in order.

| Upgrading | Read |
|---|---|
| 2.4 to 2.5, and between 2.5 releases | [`UPGRADE.md` on the `2.5` branch](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md) |
| 2.3 to 2.4 | [`UPGRADE.md` on the `2.4` branch](https://github.com/bagisto/bagisto/blob/2.4/UPGRADE.md) |
| 2.2 to 2.3 | [`UPGRADE.md` on the `2.3` branch](https://github.com/bagisto/bagisto/blob/2.3/UPGRADE.md) |
| 2.1 to 2.2 | [`UPGRADE.md` on the `2.2` branch](https://github.com/bagisto/bagisto/blob/2.2/UPGRADE.md) |

The `CHANGELOG.md` on the same branch lists what changed in each release of that line.

## Before You Upgrade

- **Back up the database and `storage/`.** Some migrations rewrite existing rows and move uploads on disk, and their `down()` methods don't restore the old values.
- **Check that `APP_URL` is the live store's address.** `Storage::url()` builds the URLs of local uploads, such as channel logos, from it.
- **Rehearse on a copy of the store**, with a copy of its data, before you upgrade production.
- **Plan for maintenance mode** while the migrations run; see the Before You Start part of each release's section in [`UPGRADE.md`](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md).
- **List your custom packages and themes**, and check each one against the changes below. Edits inside `packages/Webkul/` or `vendor/` are overwritten, so move them into a package, a theme or an event listener first; see [Extension Points at a Glance](../architecture/overview.md#extension-points-at-a-glance).

::: danger Never Run the Installer on an Existing Store
`php artisan bagisto:install` runs `db:wipe` and then `migrate:fresh`, which destroys your data. An upgrade only runs `php artisan migrate`.
:::

<a id="upgrading-from-v2-4-to-v2-5"></a>

## Changes That Affect Packages and Themes

These changes from 2.4 to 2.5.0 most often need work in a custom package or theme; `UPGRADE.md` has the migration steps. The 2.5 releases after it follow below.

- **Laravel 13 and PHP 8.4.** Several dependencies moved to a new major version, and PHP 8.4 deprecates implicitly nullable parameters, so write `?string $locale = null`. See [System Requirements](./before-you-start.md#system-requirements).
- **Search engines.** Search runs through `SearchEngineManager`: the Elasticsearch repository and jobs were replaced, the settings moved to `search_engines.*` codes, and `indexer:index --type=elastic` is now `--type=search`. See [Search Engines](../advanced/search-engines.md). A store with Elasticsearch credentials in `.env` must re-enter them in the admin after migrating; see [Configure Elasticsearch](../performance/configure-elasticsearch.md#things-to-watch).
- **Relocated configuration codes.** `sales.checkout.my_cart.summary` is now `sales.checkout.mini_cart.summary`, and `catalog.products.storefront.buy_now_button_display` is now `catalog.products.product_view_page.buy_now_button_display`. A migration moves stored values, but code reading the old codes must change; see [Relocated Configuration Codes](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#relocated-configuration-codes).
- **Storefront breadcrumbs.** Core's trails now load from the Shop package; remove them from your `routes/breadcrumbs.php`, or pages with a breadcrumb throw `DuplicateBreadcrumbException`. See [Storefront Breadcrumbs Moved Into the Shop Package](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#storefront-breadcrumbs-moved-into-the-shop-package).
- **Storage directories.** Upload directories are plural and kebab-case, such as `products/{id}`. A migration moves the files, but not code that builds a path itself. See [Storage Directories Renamed](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#storage-directories-renamed).
- **Route names and translation keys.** Route names are snake_case and translation keys kebab-case, so code naming an old one must change. See [Route Names Are snake_case](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#route-names-are-snake_case) and [Translation Keys Are kebab-case](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#translation-keys-are-kebab-case).
- **Tailwind CSS 4.** A theme or package with its own Tailwind build moves to the `@tailwindcss/vite` plugin and configures Tailwind in `app.css`. Some icon classes were renamed or removed. See [Vite-Powered Theme Assets](../theme-development/vite-powered-theme-assets.md).
- **Images.** `image_manager()` returns Laravel's `Illuminate\Image\ImageManager`, and an image template is a class whose `applyFilter()` takes and returns `Illuminate\Image\Image`. See [Image Cache](../theme-development/image-cache-templates.md).
- **Theme section media.** Sections store uploads as bare paths (`themes/...`), and static content markup may hold `__media__/...` references, so an overridden section view builds its URLs with `bagisto_theme_storage()` and passes markup through its `resolveMarkup()`. See [Theme Sections](../theme-development/theme-sections.md).
- **PostgreSQL.** Custom queries must run on MySQL, MariaDB and PostgreSQL, for example with `db_grammar()->caseInsensitiveLike()` instead of `'like'`. See [Database Compatibility](../advanced/database-compatibility.md).
- **Configuration files.** The upgrade doesn't touch your `config/` directory. Take `config/responsecache.php` from the release, and replace `config/image.php` with `config/images.php`. Take `config/broadcasting.php` too, or real-time admin notifications can't be switched on. The [configuration files section](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#configuration-files-you-maintain-yourself) of `UPGRADE.md` lists the rest.
- **Omnibus registration.** Merge the new `Webkul\Omnibus` entries into your `composer.json`, `bootstrap/providers.php` and `config/concord.php`; see [The Omnibus Package](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#the-omnibus-package).
- **Smaller renames and removals.** `core()->country_name()` and `is_empty_date()` are `countryName()` and `isEmptyDate()`, `CoreConfigRepository::recursiveArray()` and `countDim()` are `flattenToConfigValues()` and `depthOf()`, the customer phone key is `phone`, and the `downloadable_products` view is `downloadable-products`. The product image size and placeholder settings are gone; set them in your theme. Retired Magic AI models are gone, and a migration moves saved features to their replacements. See [Low Impact Changes](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#upgrading-to-v250-from-v24).

## Changes in 2.5.1

These changes from 2.5.0 to 2.5.1 most often reach a custom package or theme; [Upgrading To v2.5.1 From v2.5.0](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#upgrading-to-v251-from-v250) has the rest and the commands.

- **PHP 8.5 and Laravel Excel 4.** Bagisto also runs on PHP 8.5. `maatwebsite/excel` is `^4.0` and `enshrined/svg-sanitize` is `^1.0`, so a package requiring an older major of either stops `composer install`, and an export or import class must declare the return types of the concerns it implements. Bring the `Pdo\Mysql::ATTR_SSL_CA` change into your own `config/database.php`. See [Laravel Excel 4 And PhpSpreadsheet 5](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#laravel-excel-4-and-phpspreadsheet-5).
- **Route model binding.** The shipped `config/concord.php` sets `'register_route_models' => false`, so a route parameter named after a model, such as `{product}`, is a plain value unless the route type-hints the model. Add the key to your own copy. See [Concord No Longer Binds Route Parameters Named After Models](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#concord-no-longer-binds-route-parameters-named-after-models).
- **The cart.** `Webkul\Checkout\Cart` delegates its tax and address work to `Webkul\Checkout\Helpers\CartTax` and `CartAddress`, its `$cart` property is `protected`, and `checkout.cart.destroy.*` and `checkout.cart.validate.items.*` are new events. A package that extends the cart or listens to its events reads the cart sections, starting at [The Cart Facade Delegates Its Tax And Address Work](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#the-cart-facade-delegates-its-tax-and-address-work).
- **Admin requests.** `is_admin_request()` decides whether a request belongs to the admin panel: the admin URL and every path under it. A route that nests the admin segment further down its path, such as `/api/admin/...`, is a storefront request. See [Admin Requests Are Recognised By Their Leading Path Segment](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#admin-requests-are-recognised-by-their-leading-path-segment).
- **Image URLs.** Image URLs follow `imagecache.route`, template classes are built by the container, and an object listed in `imagecache.templates` is no longer applied. Build an image URL with `image_url($path, $template)` rather than `url('cache/...')`. See [Image Cache](../theme-development/image-cache-templates.md).
- **SVG uploads.** `Webkul\Core\Traits\Sanitizer::sanitizeSVG()` returns `bool` and deletes a file it can't parse, so an override declares the return type, and a caller refuses the upload when it returns `false`. See [Unreadable SVG Uploads Are Refused](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#unreadable-svg-uploads-are-refused).
- **Overlays.** The admin and the storefront share one `z-index` scale: drawers at `60` and `70`, modals at `80` and confirmations at `90`. An overlay of your own placed with `z-[10001]` now covers dialogs and flash messages. See [Overlays Follow One Stacking Scale](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#overlays-follow-one-stacking-scale).
- **Smaller changes.** `core()->getMaxUploadSize()` returns kilobytes as an integer. Image search uploads are kept in `search-images/{date}/` and deleted daily by `search-images:prune`, so run the scheduler. Swahili (`sw`) brings the locales to 23. The production Docker images now run a queue worker and the scheduler; see [Deployment](./deployment.md#things-to-watch).

## Changes in 2.5.2

These changes from 2.5.1 to 2.5.2 most often reach a custom package or theme; [Upgrading To v2.5.2 From v2.5.1](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#upgrading-to-v252-from-v251) has the rest and the commands. Both of its migrations rewrite existing rows, so back up the database first.

- **Admin notifications.** Notifications are typed and read per admin. `Webkul\Notification\Events\CreateOrderNotification`, `UpdateOrderNotification` and the `Order` listener are gone, and the Admin package broadcasts `Webkul\Admin\Events\NotificationCreated` as `notification-created` on the `admin.notifications` channel. A package raises notifications of its own by registering a type under `notification_types`, and its group under `notification_groups`, with a class extending `Webkul\Notification\Types\AbstractType`. See [Admin Notifications Are Typed And Read Per Admin](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#admin-notifications-are-typed-and-read-per-admin).
- **System Health.** After a signed-in admin's request, at most every five minutes, the panel checks the store and raises a notification for a stopped queue worker or scheduler, failed jobs, unconfigured mail and other problems. A package adds its own check under `system_health.checks`. Keep `php artisan schedule:run` in cron and a `queue:work` running, or the checks report them stopped.
- **Attribute groups.** A group has an `admin_name` and a `name` in each locale, kept in `attribute_group_translations`, and `$group->name` is the name in the current locale. `attribute_groups.name` stays and holds the admin name, but is deprecated. See [Attribute Groups Are Named In Each Locale](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#attribute-groups-are-named-in-each-locale).
- **Address settings.** `core()->isCountryRequired()`, `isStateRequired()` and `isPostCodeRequired()` are deprecated in favour of the `Webkul\Customer\Facades\AddressSettings` facade, which also reads the countries a channel allows. A theme overriding the checkout address form or the cart's shipping estimate points them at `shop.api.customers.addresses.allowed_countries` and `allowed_states`. See [The Storefront Can Be Limited To Some Countries](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#the-storefront-can-be-limited-to-some-countries).
- **Configuration files.** Take the new entries in `config/purify.php`, or content formatted in the editor loses its links' `target` and `rel`, floated images and table column widths on the storefront.
- **Smaller changes.** A multiselect setting can now be saved empty, so mark one that must keep an option `'validation' => 'required'`. `php artisan exchange-rate:update` exits with status 1 when the rate provider fails.

## Changes in 2.5.3

These changes from 2.5.2 to 2.5.3 most often reach a custom package or theme; [Upgrading To v2.5.3 From v2.5.2](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#upgrading-to-v253-from-v252) has the rest.

- **Concurrent requests take turns.** Placing an order holds a lock on its cart, and the storefront's cart and checkout routes and the admin's create order routes use Laravel's session blocking, so the cache store must share atomic locks between servers: `database`, `redis`, `memcached` or `dynamodb`. A route of your own that changes the cart calls `->block()`. Order and invoice numbers are reserved from the new `sequence_counters` table, and `subscribers_list` and `compare_items` get unique indexes, so add rows through `SubscribersListRepository::insertOrFirst()` and `CompareItemRepository::addIfMissing()`.
- **Settings applied on first use.** In an artisan command, a scheduled task or a queued job, `config('filesystems.*')` holds the `.env` values until something uses `Storage`, so take the disk from `Storage::getDefaultDriver()`. Name an Elasticsearch index with `ElasticSearchEngine::formatIndexName()` rather than reading `config('elasticsearch.*')`. See [Storage And Search Settings Are Applied On First Use](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#storage-and-search-settings-are-applied-on-first-use).
- **Search engines.** A package registers its own engine under the `search_engines` config key, and `SearchEngineManager::engineCode()` and `masterEngineCode()` replace the deprecated `resolveDriver()` and `getMasterEngine()`. See [Search Engines](../advanced/search-engines.md).
- **Storefront paths.** A storefront path that is not a category or product slug answers 404 instead of showing the home page, and so does a non-numeric id on the review, attribute option and booking slot routes. See [Storefront Paths That Are No Slug Answer 404](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#storefront-paths-that-are-no-slug-answer-404).
- **Overridden views.** An override of `shop::checkout.onepage.index` misses the order note, and one of `shop::categories.view` misses the new description options, so compare each with the shipped view. See [Overridden Checkout And Category Views Miss The New Options](https://github.com/bagisto/bagisto/blob/2.5/UPGRADE.md#overridden-checkout-and-category-views-miss-the-new-options).
- **Statuses and reports.** The admin prints order and invoice statuses from `admin::app.sales.orders.view.<status>` and `admin::app.sales.invoices.view.<state>`, with underscores as hyphens, so a custom status needs those keys. `Webkul\Admin\Helpers\Reporting\Product::getStockThresholdProducts()` returns products, one for each inventory source, instead of inventory rows.
- **Deprecations.** `PageRepository::isUrlKeyUnique()` gives way to `isUrlKeyUniqueInChannels()`, now that CMS pages on different channels can share a URL key, and `RazorpayController::paymentCoversCart()` and `handlePaymentSuccess()` to `paymentSettlesCart()`, `placeOrder()` and `storeOrder()`.

## Related Pages

- [Deployment](./deployment.md): what a production server needs after the upgrade.
- [Common Pitfalls](../advanced/common-pitfalls.md): the symptom, cause and fix for problems developers hit again and again, such as a PHP version error.
