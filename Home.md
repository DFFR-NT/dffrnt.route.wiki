<a name="model"></a>

## model : <code>object</code>
The `model` namespace

**Kind**: global namespace  

* [model](#model) : <code>object</code>
    * [.Connection](#model.Connection)
        * [new Connection()](#new_model.Connection_new)
        * [.init()](#model.Connection+init)
        * [.ping()](#model.Connection+ping)
        * [.keepAlive()](#model.Connection+keepAlive)
        * [.acquire(success, failure)](#model.Connection+acquire)
        * [.finish()](#model.Connection+finish)
    * [.Database](#model.Database)

<a name="model.Connection"></a>

### model.Connection
Creates a new `MySQL` Connection Pool.

**Kind**: static class of [<code>model</code>](#model)  

* [.Connection](#model.Connection)
    * [new Connection()](#new_model.Connection_new)
    * [.init()](#model.Connection+init)
    * [.ping()](#model.Connection+ping)
    * [.keepAlive()](#model.Connection+keepAlive)
    * [.acquire(success, failure)](#model.Connection+acquire)
    * [.finish()](#model.Connection+finish)

<a name="new_model.Connection_new"></a>

#### new Connection()
Instantiates a new `Connection` object

<a name="model.Connection+init"></a>

#### connection.init()
Initiates the `Database Pool`

**Kind**: instance method of [<code>Connection</code>](#model.Connection)  
<a name="model.Connection+ping"></a>

#### connection.ping()
Sends a `ping` to the `database`, expecting a response

**Kind**: instance method of [<code>Connection</code>](#model.Connection)  
<a name="model.Connection+keepAlive"></a>

#### connection.keepAlive()
Will continually `ping` the `db` at an interval specified in the `configs`

**Kind**: instance method of [<code>Connection</code>](#model.Connection)  
<a name="model.Connection+acquire"></a>

#### connection.acquire(success, failure)
Aquires a `database` connection from the `pool`

**Kind**: instance method of [<code>Connection</code>](#model.Connection)  

| Param | Type | Description |
| --- | --- | --- |
| success | <code>function</code> | A `function` to call on successful completeion |
| failure | <code>function</code> | A `function` to call if it fails to connect |

<a name="model.Connection+finish"></a>

#### connection.finish()
Closes the `database` connection

**Kind**: instance method of [<code>Connection</code>](#model.Connection)  
<a name="model.Database"></a>

### model.Database
**Kind**: static constant of [<code>model</code>](#model)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Config | <code>object</code> | The non-`pool`-specific configs |
| Config.user | <code>string</code> | Your **MySQL** `username` |
| Config.database | <code>string</code> | The name of the `database` |
| Config.connectionLimit | <code>number</code> | The maximum amount of `connections` that can be created |
| Config.multipleStatements | <code>boolean</code> | If `true`, will allow multiple `statements` in one `query` |
| Config.debug | <code>boolean</code> | If `true`, will print detailed `logs` to the console |
| Config.keepAlive | <code>number</code> | The interval at which a `ping` will be sent to the `database` |
| Pool | <code>object</code> | The `pool`-specific configs |
| Pool.[poolname | <code>number</code> | A specific `pool`, denoted by the `[poolname]` you specify |
| Pool.[poolname].host | <code>number</code> | The `host-address`  for the sepcified `pool` |
| Pool.[poolname].password | <code>number</code> | The `password` for the sepcified `pool` |
