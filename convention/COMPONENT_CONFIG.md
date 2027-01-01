# COMPONENT_CONFIG.md — the component config shape

The **cross-language** convention for a component's configuration. It applies
in every Valkyrja port, and to every contributor, human or agent. PHP spellings
are shown. `language/<name>/CONVENTIONS.md` gives the spelling of a segment in each
language.

A component gets one `ComponentNameConfigContract` for the settings that apply
to the whole component. The default adapter is the most common such setting.
Each adapter then gets its own `ComponentName<Adapter>ConfigContract`. A
contract whose settings have a usable default gets a default implementation
that drops the `Contract` suffix (`CacheConfig`, `CacheRedisConfig`). A
contract whose settings have no usable default gets none, and the service
provider throws instead of binding one.

A component whose subcomponents configure separately gets one contract for each
of them, named `ComponentName<SubComponent>ConfigContract`. An adapter of that
subcomponent carries an adapter name as well, so the extra name is what tells
the two apart.

Queue's client subcomponent holds one contract of each kind.
`Valkyrja\Queue\Client\Data\Contract\QueueClientConfigContract` configures
the subcomponent, and
`Valkyrja\Queue\Client\Data\Contract\QueueRedisClientConfigContract`
configures one adapter of it. An application names its default client through
the subcomponent contract, and
`Valkyrja\Queue\Application\Data\Contract\QueueConfigContract` is a separate
thing: it configures a queue application rather than naming a client.

These rules govern a component's own config and its adapter configs. They do
not reach an application config, which
[`ADDING_A_MODULE.md`](ADDING_A_MODULE.md) covers. `HttpConfigContract`,
`CliConfigContract` and `QueueConfigContract` are application configs. Each one
lives in the `Application\Data\` segment of its protocol, and the protocol's boot
binds it.

`Valkyrja\Bifrost\Cli\Http\Data\Contract\CliHttpConfigContract` is not an application
config. It configures the bridge from Cli to Http, so these rules govern it. Its
one setting has no usable default, so it has no default implementation, and
`CliHttpServiceProvider` throws when the application config does not implement
it.

A contract lives in the `Data\Contract\` segment of whatever it configures, and
a default implementation lives in the `Data\` segment beside it. A component's
contracts therefore sit in the component, and a subcomponent's sit in the
subcomponent, that subcomponent's adapter contracts included. The component's
service provider publishes each contract as its own container binding.

## The rules

1. **The component config does not hold the adapter configs.** The container
   resolves an adapter config only when something asks for that adapter. An
   application that uses one cache adapter never constructs the configuration
   for the other cache adapters.
2. **An adapter contract prefixes every property with the adapter name.** One
   application config class can implement several adapter contracts at once.
   Without the prefix, two adapters that both declare a `prefix` property
   collide.
3. **When two components would declare the same property for the same
   adapter, the component whose domain the adapter belongs to keeps the bare
   name.** Every other one carries its own component name. Compare the two
   names with every component name removed, because the rule has to fire
   before either one carries it. Redis is a cache, so
   `CacheRedisConfigContract` keeps `$redisHost` and a queue that reaches the
   same store carries its own name. No component owns the log adapter, so
   every component that logs through it carries its own name:
   `$cacheLogLogger`, `$mailLogLogger`.

   A contract that carries its component name carries it in every property.
   `CacheLogConfigContract` holds `$cacheLogPrefix` beside `$cacheLogLogger`,
   although no other component declares a prefix for the log adapter.

   Two cases never reach this rule. An adapter that one component configures
   alone cannot collide with anything, which is why `MailMailgunConfigContract`
   holds `$mailgunDomain` and `LogPsrConfigContract` holds `$psrName`. Two
   components can also configure one adapter and name nothing alike, as
   `ViewPhpConfigContract`'s `$phpPath` and `SessionPhpConfigContract`'s
   `$phpCookiePath` do, and the rule does not fire for them either.

4. **A subcomponent name counts as the adapter name for rule 3.** `Client`
   names a subcomponent of Http and of Queue alike, so an application config
   holding `HttpClientConfigContract` and `QueueClientConfigContract` reaches
   rule 3 and each property carries its component name. An adapter of a
   subcomponent carries both names, in the order its own contract spells
   them, as `HttpClientLogConfigContract`'s `$httpClientLogLogger` carries
   `Http`, `Client` and `Log`.

```php
// Right — `HttpClientLog` names a component, a subcomponent and an adapter,
// and the property carries all three in that order.
interface HttpClientLogConfigContract
{
    /** @var class-string<LoggerContract> */
    public string $httpClientLogLogger { get; }
}
```

```php
// Wrong — the component config holds every adapter config. An application that
// uses only the null cache still constructs the redis and the log configuration.
interface CacheConfigContract
{
    public string $defaultCache { get; }
    public CacheRedisConfig $redisCache { get; }
    public CacheLogConfig $logCache { get; }
    public CacheNullConfig $nullCache { get; }
}
```

```php
// Right — the component config holds the component-wide setting only.
interface CacheConfigContract
{
    /** @var class-string<CacheContract> */
    public string $defaultCache { get; }
}
```

```php
// Right — each adapter has its own contract, and each property carries the
// adapter prefix, so one class can implement several contracts at once.
interface CacheRedisConfigContract
{
    public string $redisHost { get; }
    public int $redisPort { get; }
    public string $redisPrefix { get; }
}

interface CacheNullConfigContract
{
    public string $nullPrefix { get; }
}
```

```php
// Right — the log adapter of each component names its own logger property, so
// one application config class sets a different logger for each component.
interface CacheLogConfigContract
{
    /** @var class-string<LoggerContract> */
    public string $cacheLogLogger { get; }
}

interface MailLogConfigContract
{
    /** @var class-string<LoggerContract> */
    public string $mailLogLogger { get; }
}
```

## The order a config declares its properties

A port declares them in one order, so the same config reads alike in every port.

1. **The default adapter first**, in the component config. `defaultLogger`,
   `defaultSession`, `defaultStore`.
2. **A required property before an optional one.** A property the application has
   to set precedes one that carries a default or takes no value.
3. **Within either group: what it addresses, where to reach it, what identifies
   the caller, then what tunes it.**

Rule 3 settles the case the first two leave open, which is a config with several
properties of the same kind.

```text
// Right — a store's config, in that order.
mysqlDb         // what it addresses
mysqlHost       // where to reach it
mysqlPort
mysqlUser       // what identifies the caller
mysqlPassword
mysqlCharset    // what tunes it
mysqlStrict     // optional from here
mysqlEngine
mysqlOptions
```

Warning: a reader uses the order to find a property, so a port that sorts
alphabetically or by type instead makes every other port's config unfamiliar.

## The application implements only what it uses

One application config class implements the component contract, and it adds an
adapter contract only when the application uses that adapter:

```php
class AppConfig extends Config implements CacheConfigContract, CacheRedisConfigContract
{
    public function __construct(
        public string $defaultCache = RedisCache::class,
        public string $redisHost = 'cache.internal',
        public int $redisPort = 6379,
        public string $redisPrefix = 'app:',
    ) {
        parent::__construct();
    }
}
```

## The service provider binds by contract

The service provider binds the application config when the application config
implements the contract. When the application config does not implement the
contract, the service provider binds the default implementation, or throws when
the contract has none:

```php
public static function publishRedisConfig(ContainerContract $container): void
{
    $config = $container->getSingleton(ConfigContract::class);

    if ($config instanceof CacheRedisConfigContract) {
        $container->setSingleton(CacheRedisConfigContract::class, $config);

        return;
    }

    $container->setSingleton(CacheRedisConfigContract::class, new CacheRedisConfig());
}
```
