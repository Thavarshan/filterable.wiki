## Namespace

`Filterable`

## Overview

The `Filter` class is crafted to dynamically apply filtering criteria to Eloquent query builders within a Laravel application. It offers robust features including caching of query results, user-specific filtering, and a flexible mechanism to define and apply both pre-defined and custom filters. This class is ideal for scenarios where dynamic query manipulation based on user input or application state is required.

## Usage

To utilize the `Filter` class, extend it within your Laravel application. Define specific filter methods corresponding to your application's filtering logic. Optionally, configure caching and user-specific behaviors to optimize performance and relevancy of query results.

## Properties

- **$builder** (`\Illuminate\Database\Eloquent\Builder`): Holds the Eloquent query builder instance that filters are applied to.
- **$request** (`\Illuminate\Http\Request`): Captures the current HTTP request, providing access to request parameters that may dictate filtering logic.
- **$cache** (`\Illuminate\Contracts\Cache\Repository`): Manages caching, allowing for the temporary storage of query results to enhance performance.
- **$filters** (`array<string>`): Lists all the filters that have been registered and are available for use.
- **$filterables** (`array<string, mixed>`): Stores the current state of filters being applied, including their parameters.
- **$currentFilters** (`array<string>`): Tracks filters currently in use for the query.
- **$cacheExpiration** (`int`): Specifies the duration in minutes that query results should be cached.
- **$forUser** (`\Illuminate\Contracts\Auth\Authenticatable|null`): Specifies the user context for which the query should be filtered, enabling user-specific query results.
- **$preFilters** (`Closure|null`): Holds a closure that defines any filters to be applied prior to the main filters.
- **$options** (`array<string, mixed>`): Contains additional configuration options that may influence how filters are applied.
- **$filterMethodMap** (`array<string, string>`): Maps filter keys to method names, allowing dynamic method invocation based on filter names.

## Methods

### apply

**Signature:** `apply(Builder $builder, ?array $options = []): Builder`

**Description:** Main method to apply all set filters to the provided Eloquent builder. This method orchestrates the application of user-specific filters, pre-filters, and dynamic filters based on the current state.

**Parameters:**
- **$builder** (`Builder`): The Eloquent query builder instance.
- **$options** (`array|null`): Optional additional parameters that may affect filter application.

**Returns:** An updated instance of `\Illuminate\Database\Eloquent\Builder` with filters applied.

**Example:**
```php
$postFilter = new PostFilter(request());
$filteredQuery = $postFilter->apply(Post::query());
$posts = $filteredQuery->get();
```

### setBuilder

**Signature:** `setBuilder(Builder $builder): self`

**Description:** Sets the internal builder instance that will be used to apply filters.

**Parameters:**
- **$builder** (`Builder`): The Eloquent query builder instance.

**Returns:** The filter instance itself for method chaining.

**Example:**
```php
$filter->setBuilder(Post::query());
```

### forUser

**Signature:** `forUser(?Authenticatable $user): self`

**Description:** Specifies the authenticated user for which the query should be specifically filtered. This is typically used in multi-user applications where data segregation by user is required.

**Parameters:**
- **$user** (`Authenticatable|null`): The user instance or null.

**Returns:** The filter instance itself for method chaining.

**Example:**
```php
$filter->forUser(auth()->user());
```

### setCacheExpiration

**Signature:** `setCacheExpiration(int $value): self`

**Description:** Sets the time in minutes for which query results should be cached, improving performance for repeated queries.

**Parameters:**
- **$value** (`int`): The number of minutes to cache the query results.

**Returns:** The filter instance itself for method chaining.

**Example:**
```php
$filter->setCacheExpiration(10);  // Cache results for 10 minutes
```

### applyFilterables

**Signature:** `protected applyFilterables(): void`

**Description:** Internally used to apply dynamic filters to the query. If caching is enabled and applicable, this method will also manage the caching logic.

**Example:** *Internal use only; not directly accessible.*

### applyPreFilters

**Signature:** `protected applyPreFilters(): void`

**Description:** Applies any pre-filters that have been set via `registerPreFilters`. This is done
