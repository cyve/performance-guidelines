# Doctrine performance guidelines

- [Avoid N+1 queries](#avoid-n1-queries)
- [Use the right fetch mode](#use-the-right-fetch-mode)
- [Use the right relationship type](#use-the-right-relationship-type)
- [Use the right hydratation mode](#use-the-right-hydratation-mode)
- [Use partial objects](#use-partial-objects)
- [Use joins smartly](#use-joins-smartly)
- [Use references](#use-references)
- [Use custom hydrator](#use-custom-hydrator)
- [Use batch processing](#use-batch-processing)
- [Iterate on large results](#iterate-on-large-results)
- [Disable logging and profiling](#disable-logging-and-profiling)
- [Configure cache](#configure-cache)
- [Use `#Cache` attribute on entity](use-cache-attribute-on-entity)
- [Use cache on query](#use-cache-on-query)
- [Use read-only entities](#use-read-only-entities)
- [Disable query buffer while performing read-only queries](#disable-query-buffer-while-performing-read-only-queries)
- [Fetch DTOs](#fetch-dtos)
- [Use "DEFERRED_EXPLICIT" change tracking policy](#use-deferred_explicit-change-tracking-policy)
- [Use paginator](#use-paginator)
- [Use indexes](#use-indexes)
- [Use replica connection](#use-replica-connection)
- [Other best practices](#other-best-practices)
- [Links](#links)

### Avoid N+1 queries
**1) "eager" fetch mode**

Doctrine will use join to fetch all book's authors
```php
class Book {
    #[ORM\ManyToOne(fetch: 'EAGER')]
    public Author $author;
}
```

**2) join in repository methods**

Doctrine will use join to fetch all book's authors
```php
class BookRepository {
    public function findWithAuthor(int $authorId): array
    {
        return $this->createQueryBuilder('b')
            ->select('b', 'a')
            ->leftJoin('b.author', 'a')
            ->getQuery()
            ->getResult();
    }
}
```

**3) fetch sub-objects in a separate query**

Doctrine will fetch all sub-objects in one separate query and will cache them
```php
class BookRepository {
    public function findWithAuthor(int $authorId): array
    {
        $books = $this->findAll();
        
        // fetch authors and populate cache
        $authorIds = array_map(fn (Book $book) => $book->author->id, $books);
        $authors = $this->createQueryBuilder('a')
            ->where('id IN (:ids)')->setParameter('ids', $authorIds)
            ->getQuery()
            ->getResult();

        return $books;
    }
}
```

### Use the right fetch mode
```php
/* @ORM\OneToMany(targetEntity="Item", fetch="EAGER") */
private Collection $items;
```
`LAZY` : relation will be loaded as reference (default)  
`EAGER` : relation will be fully loaded  
`EXTRA_LAZY` : allows to perform operations on collections (ex: `$items->count()`, `$items->get($key)`, `$items->contains($object)`) without loading the full data

- https://www.doctrine-project.org/projects/doctrine-orm/en/3.6/reference/attributes-reference.html#onetomany
- https://www.doctrine-project.org/projects/doctrine-orm/en/3.6/tutorials/extra-lazy-associations.html

### Use the right relationship type
- Use ``relations instead of `OneToOne` to take advandage of lazy loading

### Use the right hydratation mode
```php
$query = $em->createQuery('SELECT u FROM App\Entity\User u');
$users = $query->getResult(Query::HYDRATE_ARRAY);
```
`HYDRATE_OBJECT` : return object hydrated through reflection (default)  
`HYDRATE_SIMPLEOBJECT` : same as above but without relations  
`HYDRATE_ARRAY` : return deduplicated associative array  
`HYDRATE_SCALAR` : return raw SQL data  
`HYDRATE_SINGLE_SCALAR` : return scalar if the query result is a single scalar (ex: `SELECT COUNT(*) FROM user`)  
`HYDRATE_SCALAR_COLUMN` : return array of scalars if the query result is a column (ex: `SELECT p.id FROM user`)

- https://www.doctrine-project.org/projects/doctrine-orm/en/2.11/reference/dql-doctrine-query-language.html#hydration-modes

### Use partial objects
```php
// return object with only `id` and `name` properties hydrated. The other properties are null.
$query = $em->createQuery("SELECT PARTIAL u.{id,name} FROM App\Entity\User u");

// same with query builder
$query = $em->createQueryBuilder('e')->select('PARTIAL u.{id,name}')->getQuery();

// return object with only identifier hydrated. The other properties are null.
$query = $em->getPartialReference(User::class, $id);
```

- https://www.doctrine-project.org/projects/doctrine-orm/en/2.11/reference/partial-objects.html

### Use joins smartly
```php
$qb->select('p', 'c')
   ->from(Product::class, 'p')
   ->leftJoin('p.category', 'c');
```

### Use references
```php
// return reference to object. Did not request the database
$foo = $em->getReference(Foo::class, $id);
$entity->addFoo($foo);
```

- https://www.doctrine-project.org/projects/doctrine-orm/en/3.5/reference/advanced-configuration.html#reference-proxies

### Use custom hydrator
```yaml
# config/packages/doctrine.yaml
doctrine:
    orm:
        hydrators:
            CustomHydrator: App\Doctrine\Hydrator\CustomHydrator
```
```php
# or in PHP
$entityManager
    ->getConfiguration()
    ->addCustomHydrationMode('CustomHydrator', CustomHydrator::class);
```
```php
class CustomHydrator extends \Doctrine\ORM\Internal\Hydration\AbstractHydrator
{
    protected function hydrateAllData(): mixed
    {
        $results = [];
        while ($row = $this->statement()->fetchAssociative()) {
            // hydrate $results;
        }
        return $results;
    }
}
```
```php
$objects = $repository
    ->createQueryBuilder('o')
    ->getQuery()
    ->getResult('CustomHydrator');
```

### Use batch processing
```php
$batchSize = 10;
for ($i = 1; $i <= 1000; ++$i) {
    // do stuff
    $i++;
    if (($i % $batchSize) === 0) {
        $em->flush();
        $em->clear(); // detach flushed objects
    }
}
$em->flush(); // persist remaining objects
$em->clear();
```

- https://www.doctrine-project.org/projects/doctrine-orm/en/2.11/reference/batch-processing.html

### Iterate on large results
```php
$query = $this->em->createQuery('SELECT u FROM App\Entity\User u');
foreach ($query->toIterable([], Query::HYDRATE_OBJECT) as $object) {
    // do stuff
    $this->em->detach($object); // detach entity
}
```
- https://www.doctrine-project.org/projects/doctrine-orm/en/2.11/reference/batch-processing.html#iterating-large-results-for-data-processing

To avoid SQL buffered queries, mix iteration and batch queries :
```php
$id = 0;
do {
    $query = $repository->createQueryBuilder('e')
        ->andWhere('e.id > :id')
        ->setParameter('id', $id)
        ->setMaxResults(10)
        ->getQuery();
    $results = $query->toIterable();
    $hasResults = false;
    foreach ($results as $result) {
        $hasResults = true;
        $id = $entity->getId();
        yield $entity;
    }
} while ($hasResults);
```

Fetch only IDs and hydrate each entity just before you need it
```php
foreach ($repository->iterateIdsAsc() as $id) {
    $entity = $repository->find($id);
    // do stuff
    if (++$i % 100 === 0) {
        $em->clear(); // release memory
    }
}
```

### Disable logging and profiling
```yaml
# config/packages/doctrine.yaml
doctrine:
  dbal:
    logging: "%kernel.debug%" // logging will be disabled if you set `APP_DEBUG=false` in `dev` or `test` env.
    profiling: "%kernel.debug%"
```

### Configure cache
```yaml
# config/packages/doctrine.yaml
when@prod:
    doctrine:
        orm:
            metadata_cache_driver: # will cache the entities metadata in the "system" cache
                type: pool
                pool: doctrine.system_cache_pool
            query_cache_driver: # will cache the computed DQL queries in the "system" cache
                type: pool
                pool: doctrine.system_cache_pool
            result_cache_driver: # will cache the queries results in the "app" cache
                type: pool
                pool: doctrine.result_cache_pool
    framework:
        cache:
            system: cache.adapter.system
            app: cache.adapter.apcu
            pools:
                doctrine.result_cache_pool:
                    adapter: cache.app
                doctrine.system_cache_pool:
                    adapter: cache.system
```

- https://www.doctrine-project.org/projects/doctrine-orm/en/2.11/reference/caching.html
- https://www.doctrine-project.org/projects/doctrine-orm/en/2.11/reference/second-level-cache.html
- https://symfony.com/doc/current/reference/configuration/doctrine.html#caching-drivers
- https://symfony.com/doc/current/cache.html

### Use `#Cache` attribute on entity
```yaml
# config/packages/doctrine.yaml
doctrine:
    orm:
        second_level_cache:
            enabled: true
```
```php
#[ORM\Entity]
#[Cache(usage: "READ_ONLY")]
class Product
{
    // READ_ONLY mode : no updates
    #[ORM\OneToMany, Cache(usage: "READ_ONLY")]
    private Collection $reviews;

    // NONSTRICT_READ_WRITE mode : avoid obsolete data
    #[ORM\ManyToMany, [Cache(usage: "NONSTRICT_READ_WRITE")]
    private Collection $relatedProducts;

    // READ_WRITE mode : always up-to-date
    #[ORM\OneToOne, Cache(usage: "READ_WRITE")]
    private ?Stock $stock = null;
}
```

### Use cache on query
```php
// Enable cache for query
$query->enableResultCache();

// Set cache TTL
$query->setResultCacheLifetime(3600);

// Set custom cache ID instead of random generated hash
$query->setResultCacheId('my_custom_id');

// Set both TTL and cache ID
$query->enableResultCache(3600, 'my_custom_id');

// Disable cache for this query
$query->disableResultCache();
```

- https://www.doctrine-project.org/projects/doctrine-orm/en/3.5/reference/caching.html#result-cache

### Use read-only entities
```php
/* @Entity(readOnly=true) */
class User {}
```
The object can only be persisted, read, detached and removed. Updates will be skipped during flush.
```php
// explicitally mark object as read only
$user = $em->find(User::class, $id);
$em->getUnitOfWork()->markReadOnly($user);

$users = $em->createQuery('SELECT u FROM App\Entity\User u')
  ->setHint(Query::HINT_READ_ONLY, true)
  ->getResult();
```

- https://www.doctrine-project.org/projects/doctrine-orm/en/2.11/reference/improving-performance.html#read-only-entities
- https://www.doctrine-project.org/projects/doctrine-orm/en/2.11/reference/annotations-reference.html#entity

### Disable query buffer while performing read-only queries
`'driverOptions' => [PDO::MYSQL_ATTR_USE_BUFFERED_QUERY => false]`  
Doctrine fetches one line at a time, then remove it from the memory.

### Fetch DTOs
```php
class ProductView {
    public function __construct(public string $name, public int $price) {}
}

/** @var iterable<ProductView> $results **/
$results = $this->getEntityManager()->createQueryBuilder()
        ->select('NEW App\ModelView\ProductView(p.name, p.price)')
        ->from('App\Entity\Product', 'p')
        ->getQuery()
        ->toIterable();
// OR
$results = $em->createQuery('SELECT NEW App\ModelView\ProductView(p.name, p.price) FROM App\Entity\Product p')->toIterable();
```

### Use "DEFERRED_EXPLICIT" change tracking policy
Doctrine checks for changes only if the object goes through a persist or through a save cascade.
```php
#[Entity]
#[ChangeTrackingPolicy('DEFERRED_EXPLICIT')]
class User
{
    // ...
}
```
- https://www.doctrine-project.org/projects/doctrine-orm/en/latest/reference/change-tracking-policies.html#deferred-explicit
  https://www.doctrine-project.org/projects/doctrine-orm/en/latest/reference/attributes-reference.html#changetrackingpolicy

### Use paginator
```php
$query = $this->createQueryBuilder('e')
    ->setFirstResult(($page - 1) * $limit)
    ->setMaxResults($limit)
    ->getQuery();
$paginator = new Paginator($query);
$items = iterator_to_array($paginator);
$totalCount = count($paginator);
```

### Use indexes
```
#[ORM\Entity]
#[ORM\Index(name: 'idx_sku', columns: ['sku'])]
#[ORM\Index(name: 'idx_category', columns: ['category_id'])]
class Product
{
    #[ORM\Column]
    private string $sku;
    #[ORM\ManyToOne]
    private Category $category;
}
```

**Partial indexes**
```php
#ORM\Index(columns: ['status', 'created_at'], where: "status = 'active'")
```

**Composite indexes**
```php
#ORM\Index(name: 'author_status_idx', columns: ['author_id', 'status'])
```

### Use replica connection
Doctrine will use the primary connection to perform "write" operations (`INSERT`, `UPDATE`, `DELETE`, etc.) and replica connection to perform "read" operations (`SELECT`, etc.)
```ini
# .env
DATABASE_URL="mysql://user:password@mysql:3306/database"
DATABASE_REPLICA_URL="mysql://ro_user:password@mysql:3306/database"
```
```yaml
# config/packages/doctrine.yaml
when@prod:
    doctrine:
        dbal:
            url: '%env(resolve:DATABASE_URL)%'
            replicas:
                replica_1:
                    url: '%env(resolve:DATABASE_REPLICA_URL)%'
```

### Other best practices
- Avoid complex joins
- Avoid inheritance mapping
- Avoid bidirectional relations
- Avoid using lifecycle events
- Avoid using `cascade`
- Avoid using quotes or special characters in table/column names
- Avoid composite identifiers
- Do not map foreign keys to fields in an entity
- Define transactions explicitally
- Initialize collections in the constructor
- Avoid using `findAll()` on big tables, use pagination/batch processing instead
- Avoid calling `flush()` more than once
- Disable SQL logger for background jobs

### Links
- https://www.doctrine-project.org/projects/doctrine-orm/en/latest/reference/improving-performance.html
- https://www.doctrine-project.org/projects/doctrine-orm/en/latest/reference/second-level-cache.html
- https://www.doctrine-project.org/projects/doctrine-orm/en/latest/reference/best-practices.html
