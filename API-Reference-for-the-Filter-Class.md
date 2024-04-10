The `Filter` class in the `Filterable` namespace is designed to be used with Laravel's Eloquent query builder, allowing for the dynamic application of filters based on the incoming HTTP request. It supports caching, filtering by authenticated user, and pre-filtering.

### Properties

- **$builder** (`\Illuminate\Database\Eloquent\Builder`): The Eloquent builder instance.
- **$request** (`\Illuminate\Http\Request`): The current HTTP request.
- **$cache** (`\Illuminate\Contracts\Cache\Repository`): The cache repository instance.
- **$filters** (`array<string>`): The registered filters.
- **$filterables** (`array<string, mixed>`): The current filters being applied.
- **$currentFilters** (`array<string>`): The current filters being applied.
- **$cacheExpiration** (`int`): The cache expiration time in minutes.
- **$forUser** (`\Illuminate\Contracts\Auth\Authenticatable|null`): The authenticated user to filter by.
- **$preFilters** (`Closure|null`): The pre-filters to apply to the query.
- **$options** (`array<string, mixed>`): Extra options for the filter.
- **$filterMethodMap** (`array<string, string>`): The map of filter methods to their respective filter functions.

### Methods

#### `__construct(Request $request, ?Cache $cache = null)`
Constructs a new filter instance with the given request and optionally a cache repository.

#### `apply(Builder $builder, ?array $options = []): Builder`
Applies all registered filters, pre-filters, and filters for the authenticated user to the provided builder instance.

#### `applyFilterable(mixed $value, string $filter): void`
Applies a specific filter to the query.

#### `applyForUserFilter(): void`
Applies a filter for a specific user if it's set.

#### `applyPreFilters(): void`
Applies the pre-filters to the query.

#### `applyFilterables(): void`
Applies filters to the query and caches the results if caching is enabled.

#### `buildCacheKey(): string`
Builds a unique cache key based on the filters and the authenticated user.

#### `getFilterables(): array<string>`
Returns the registered filters.

#### `getFilters(): array<string>`
Returns the filters from the request.

#### `appendFilterable(string $key, mixed $value): self`
Adds a filterable value to the filter.

#### `forUser(?Authenticatable $user): self`
Sets the authenticated user to filter by.

#### `getCurrentFilters(): array<string>`
Returns the current filters being applied.

#### `registerPreFilters(Closure $callback): self`
Registers pre-filters to apply to the query.

#### `getCacheExpiration(): int`
Gets the cache expiration time.

#### `setCacheExpiration(int $value): self`
Sets the cache expiration time.

#### `getOptions(): array<string, mixed>`
Gets extra options for the filter.

#### `setOptions(array<string, mixed> $options): self`
Sets extra options for the filter.

#### `getBuilder(): Builder`
Gets the Eloquent builder instance.

#### `setBuilder(Builder $builder): self`
Sets the Eloquent builder instance.

#### `setUseCache(bool $useCache): self`
Enables or disables caching of the query results.

#### `clearCache(): void`
Clears the cache for the current filter instance.

#### `getCacheHandler(): Cache`
Gets the cache handler instance.

#### `setCacheHandler(Cache $cache): self`
Sets the cache handler instance.