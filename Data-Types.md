## Introduction
Data types play an integral role in how users interact with databases and is therefore an important component of any dialect’s design. Despite its excellent documentation, the SQLAlchemy Type API which underlies the functionality of these data types can be quite complicated at times. That being said, we’ll start by taking a look at some of the API’s more high-level ideas, especially as they pertain to the practical usage of the Teradata dialect. The latter half of this article will then be dedicated to providing comprehensive documentation for the types supported by the dialect as well as examples of how those types should be used.


## Convention and Usage
The SQLAlchemy Type API outlines a general framework for how dialects are expected to implement their data types. For one, it expressly specifies a convention establishing what data types should be available from a dialect and how such types are to be named. These basic guidelines should be universally adhered to across all dialect implementations and the Teradata dialect likewise follows these very standards.

As suggested, the aforementioned conventions are deeply rooted in the SQLAlchemy Type API and its respective documentation. Those sections of the documentation covering data types invariably emphasize a distinction between two classes of types, the so called SQLAlchemy *generic* types and the *SQL standard and multiple-vendor* types. We now offer a brief description of each in the sections that directly follow.

### SQLAlchemy Generic Types
The SQLAlchemy generic types is a family of data types designed to work universally across all database backends. What this means is that the set of generic types directly offered by the SQLAlchemy `sqltypes` module should be supported by all dialect platforms regardless of their corresponding backend. Generics are malleable and thereby offer users the general capacity to loosely specify types and defer their interpretation to the dialect. The interpretation of these generic types across different dialects and backends are expected to differ, but such discrepancies are not relevant to the end users as the underlying mechanisms for managing such details--details such as type coercion and bind/result processing--should already be handled transparently by the dialect implementation. As such, generic types offer the flexibility and expressivity of type emulation to both end users and dialect implementers alike by prescribing a generic selection of types that can each seamlessly be adapted to their corresponding concrete SQL type by the underlying dialect implementation.

The Teradata dialect provides full support for these generic types. They can be imported from the `sqlalchemy.sql.sqltypes` module and are distinguishable by their lowercase names; e.g. `Boolean`, `Integer`, etc.

### SQL Types
The SQL standard/multiple-vendor types and vendor-specific types (henceforth referred to together as 'SQL types'), unlike their generic counterparts, represent database-specific, native SQL types. While the very purpose of the generic types is to offer flexible interpretability, the purpose of these SQL types is instead rooted in their exactness. Unlike generic types, SQL types each precisely correspond to a native SQL type of the particular backend that supports it. Thereby, users wishing to precisely reference exact database types should be employing, rather than generic types, SQL types that afford them complete control over the emitted type signature. That being said, the types belonging to this category are not guaranteed to work across all backends and dialects, but rather only on a specific set of them that explicitly support the types by name. For example, the SQL standard/multiple-vendor types that are exported by SQLAlchemy may not all behave in the same manner across different dialect implementations. Likewise, vendor-specific types that are exported only by specific dialects can differ in their implementation across those dialects and are often designed to work only with their particular dialect and backend. From this description we can conclude that SQL types offer the precision that comes from exact type matching, but incurs the judgement of the end user to know when some specific data type is explicitly suited.

The Teradata dialect provides limited support for the SQL standard/multiple-vendor types and makes no guarantee for external, vendor-specific types. The SQL standard types are accessible from the `sqlalchemy.sql.sqltypes` module and are distinguishable by their uppercase names; e.g. `BOOLEAN`, `INTEGER`, etc. We should note though that importing and using these data types directly from the SQLAlchemy package is highly discouraged. The SQL types are best accessed by importing them from the dialect corresponding to the backend that you're using. That way, you can be completely sure that each imported data type is actually compatible with your database of choice.

#### TLDR
So which types should you be using?
- Use SQLAlchemy generic types when you don’t care about the exact database SQL types that get generated and let the dialect take care of the rest for you.
- Use SQL types that you import directly from your dialect of choice when you want that exact type emitted in the backend (the name of the type in SQLAlchemy should almost strictly match that of the corresponding SQL type from the database).

Specifically for the Teradata dialect, we suggest you use *only* the types available from our dialect and that you refrain from using any SQL standard/multiple-vendor types from the SQLAlchemy package directly as we don’t fully guarantee support for all of them. Note that there really is no need to use anything outside of our dialect specification anyways as the dialect implementation already provides a fairly comprehensive set of types for working with Teradata as it stands.

#### References
For more information on the generic and SQL standard/multiple-vendor types, the SQLAlchemy [documentation](http://docs.sqlalchemy.org/en/latest/core/type_basics.html#sql-standard-and-multiple-vendor-types) provides the most comprehensive overview. To learn more about the type convention, reading through the document provided [here](https://github.com/zzzeek/sqlalchemy/blob/b9d0e2d5c55f68193fae001bb553a51018ab8ed6/lib/sqlalchemy/dialects/type_migration_guidelines.txt) is highly advised.


## Teradata Supported Types
The SQLAlchemy Teradata dialect supports all the types that are available from the module’s namespace. Following SQLAlchemy conventions, the SQL standard/multiple-vendor types that are natively supported by the Teradata database but admits no backend-specific behavior are included in the namespace without modification. Supported types that are specific to Teradata or otherwise admits special behavior and/or require arguments particular to the Teradata database are implemented in `types.py` and are also included in the namespace. In addition to these concrete SQL types, the dialect also guarantees that all SQLAlchemy generic types should work correctly with the Teradata database as well. With this family of types, the name of the lowercase generic types will not necessarily correspond to that of the native SQL types that they emulate. As previously mentioned, this mismatch is largely unimportant, and even intended, as the dialect is designed to provide all the necessary interpretation and bind/result processing for these types as necessary. The Teradata dialect currently offers a reasonably complete set of types supported by the Teradata backend. Below, you will find an exhaustive list of these supported types along with the relevant documentation for them.

Note: you can also use the Python `help()` built-in function to obtain the docstring for each of the types described (which may actually be more up to date than the information below). Nevertheless, these various docstrings have been compiled into one centralized resource for your convenience.

#### Unmodified SQL Standard Types

<pre><i>class</i> sqlalchemy_teradata.<b>INTEGER</b></pre>

> The Teradata INTEGER SQL type. This type represents a signed, binary integer value from -2,147,483,648 to 2,147,483,647.

<pre><i>class</i> sqlalchemy_teradata.<b>SMALLINT</b></pre>

> The Teradata SMALLINT SQL type. This type represents a signed binary integer value in the range -32768 to 32767.

<pre><i>class</i> sqlalchemy_teradata.<b>BIGINT</b></pre>

> The Teradata BIGINT SQL type. This type represents a signed, binary integer value from -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807.

<pre><i>class</i> sqlalchemy_teradata.<b>DECIMAL</b>(<i>precision=None, scale=None</i>)</pre>

> The Teradata DECIMAL SQL type. This type represents a decimal number of n digits, with m of those n digits to the right of the decimal point. Note that the NUMERIC type is an alias of DECIMAL.
>
>> **precision** - The precision (the maximum number of digits that can be stored). The range is from 1 through 38.
>>
>> **scale** - The scale (the number of fractional digits). The range is from 0 through n. When values are not specified for n, m, then the default is DECIMAL(5, 0). When a value is not specified for m, then the default is DECIMAL(n, 0).

<pre><i>class</i> sqlalchemy_teradata.<b>DATE</b></pre>

> The Teradata DATE SQL type. This type identifies a field as a DATE value and simplifies handling and formatting of date variables.

#### SQL Standard Types with Teradata-specific Arguments

<pre><i>class</i> sqlalchemy_teradata.<b>FLOAT</b></pre>

> The Teradata FLOAT SQL type. This type represent values in sign/magnitude form ranging from 2.226 x 10^-308 to 1.797 x 10^308. Note that the REAL and DOUBLE PRECISION types are aliases of FLOAT.

<pre><i>class</i> sqlalchemy_teradata.types.<b>TIME</b>(<i>precision=6, timezone=false</i>)</pre>

> The Teradata TIME SQL type. This type identifies a field as a time value.
>
>> **precision** - optional fractional seconds precision. A single digit representing the number of significant digits in the fractional portion of the SECOND field. Valid values range from 0 to 6 inclusive. The default precision is 6.
>>
>> **timezone** - If set to True creates a Time WITH TIME ZONE type.

<pre><i>class</i> sqlalchemy_teradata.types.<b>TIMESTAMP</b>(<i>precision=6, timezone=false</i>)</pre>

> The Teradata TIMESTAMP SQL type. This type identifies a field as a timestamp value.
>
>> **precision** - optional fractional seconds precision. A single digit
representing the number of significant digits in the fractional
portion of the SECOND field. Valid values range from 0 to 6 inclusive.
The default precision is 6.
>>
>> **timezone** - If set to True creates a Time WITH TIME ZONE type.

<pre><i>class</i> sqlalchemy_teradata.types.<b>CHAR</b>(<i>length=1, charset=None</i>)</pre>

> The Teradata CHAR SQL type. This type represents a fixed-length character string for Teradata Database internal character storage.
>
>> **length** - number of characters or bytes allocated. Maximum value for n depends on the character set. For LATIN - 64000 characters, For UNICODE - 32000 characters, For KANJISJIS - 32000 bytes. If a value for n is not specified, the default is 1.
>>
>> **charset** - Server character set for the character column.<br/>
 Supported values:<br/>
>>> 'LATIN': fixed 8-bit characters from the ASCII ISO 8859 Latin1
or ISO 8859 Latin9.<br/>
'UNICODE': fixed 16-bit characters from the UNICODE 6.0 standard.<br/>
'GRAPHIC': fixed 16-bit UNICODE characters defined by IBM for DB2.<br/>
'KANJISJIS': mixed single byte/multibyte characters intended for
Japanese applications that rely on KanjiShiftJIS characteristics.<br/><br/>
**Note:** GRAPHIC(n) is equivalent to CHAR(n) CHARACTER SET GRAPHIC

<pre><i>class</i> sqlalchemy_teradata.types.<b>VARCHAR</b>(<i>length=None, charset=None</i>)</pre>

> The Teradata VARCHAR SQL type. This type represents a variable length character string of length 0 to n for Teradata Database internal character storage. LONG VARCHAR specifies the longest permissible variable length character string for Teradata Database internal character storage.
>
>> **length** - Optional 0 to n. If None, LONG is used
(the longest permissible variable length character string)
>>
>> **charset** - optional character set for varchar.
>>> **Note:** VARGRAPHIC(n) is equivalent to VARCHAR(n) CHARACTER SET GRAPHIC

<pre><i>class</i> sqlalchemy_teradata.types.<b>CLOB</b>(<i>length=None, charset=None, multiplier=None</i>)</pre>

> The Teradata CLOB SQL type. This type represents a large character string. A character large object (CLOB) column can store character data, such as simple text or HTML.
>
>> **length** - Optional length for clob. For Latin server character set, length cannot exceed 2097088000. For Unicode server character set, length cannot exceed 1048544000. If no length is specified then the maximum is used.
>>
>> **multiplier** - Either 'K', 'M', or 'G'.<br/>
>>> **K** specifies the number of characters to allocate as nK, where K=1024.<br/>
(For Latin char sets, n < 2047937 and for Unicode charsets, n < 1023968)<br/><br/>
**M** specifies the number of characters to allocate as nM, where M=1024K.<br/>
(For Latin char sets, n < 1999 and for Unicode charsets, n < 999)<br/><br/>
**G** specifies the number of characters to allocate as nG, where G=1024M.<br/>
(For Latin char sets, n must be 1 and charset must be LATIN)<br/><br/>
>> If multiplier is None, the length is interepreted as bytes (B).
>>
>> **charset** - LATIN (fixed 8-bit characters ASCII ISO 8859 Latin1 or ISO 8859 Latin9) or UNICODE (fixed 16-bit characters from the UNICODE 6.0 standard)

#### Teradata-specific Types

<pre><i>class</i> sqlalchemy_teradata.types.<b>NUMBER</b>(<i>precision=None, scale=None</I>)</pre>

> The Teradata NUMBER SQL type. This type represents a numeric value with optional precision and scale limitations.
>
>> **precision** - max number of digits that can be stored. Valid values range from 1 to 38.
>>
>> **scale** - number of fractional digits of precision to the right of the decimal point. Valid values range from 0 to precision.
>>
>> **Note:** Both parameters are optional. When both are left unspecified, defaults to NUMBER with the system limits for precision and scale.

<pre><i>class</i> sqlalchemy_teradata.types.<b>BYTEINT</b></pre>

> The Teradata BYTEINT SQL type. This type represents a one byte signed integer.

<pre><i>class</i> sqlalchemy_teradata.types.<b>BYTE</b>(<i>length=None</i>)</pre>

> The Teradata BYTE SQL type. This type represents a fixed-length binary string and is equivalent to the BINARY SQL standard type.
>
>> **length** - Optional 1 to n. Specifies the number of bytes in the fixed-length binary string. The maximum value for n is 64000.

<pre><i>class</i> sqlalchemy_teradata.types.<b>VARBYTE</b>(<i>length=None</i>)</pre>

> The Teradata VARBYTE SQL type. This type represents a variable-length binary string and is equivalent to the VARBINARY SQL standard type.
>
>> **length** - Optional 1 to n. Specifies the number of bytes in the fixed-length binary string. The maximum value for n is 64000.

<pre><i>class</i> sqlalchemy_teradata.types.<b>BLOB</b>(<i>length=None, multiplier=None</I>)</pre>

> The Teradata BLOB SQL type. This type represents a large binary string of raw bytes. A binary large object (BLOB) column can store binary objects, such as graphics, video clips, files, and documents.
>
>> **length** - Optional 1 to n. Specifies the number of bytes allocated for the BLOB column. The maximum number of bytes is 2097088000, which is the default if n is not specified.
>>
>> **multiplier** - Either 'K', 'M', or 'G'.<br/>
>>> **K** specifies the number of characters to allocate as nK, where K=1024.<br/>
(For Latin char sets, n < 2047937 and for Unicode charsets, n < 1023968)<br/><br/>
**M** specifies the number of characters to allocate as nM, where M=1024K.<br/>
(For Latin char sets, n < 1999 and for Unicode charsets, n < 999)<br/><br/>
**G** specifies the number of characters to allocate as nG, where G=1024M.<br/>
(For Latin char sets, n must be 1 and charset must be LATIN)<br/><br/>
>> If multiplier is None, the length is interepreted as bytes (B).
>>
>> **Note:** If you specify a multiplier without specifying the length, the multiplier argument will simply get ignored. On the other hand, specifying a length without a multiplier will implicitly indicate that the length value should be interpreted as bytes (B).

<pre><i>class</i> sqlalchemy_teradata.types.<b>INTERVAL_YEAR</b>(<i>precision=None</i>)</pre>

> The Teradata INTERVAL YEAR SQL type. This type identifies a field defining an interval of time in years.
>
>> **precision** - permitted range of digits for year ranging from 1 to 4.

<pre><i>class</i> sqlalchemy_teradata.types.<b>INTERVAL_YEAR_TO_MONTH</b>(<i>precision=None</i>)</pre>

> The Teradata INTERVAL YEAR TO MONTH SQL type. This type identifies a field defining an interval of time in years and months.
>
>> **precision** - permitted range of digits for year ranging from 1 to 4.

<pre><i>class</i> sqlalchemy_teradata.types.<b>INTERVAL_MONTH</b>(<i>precision=None</i>)</pre>

> The Teradata INTERVAL MONTH SQL type. This type identifies a field defining an interval of time in months.
>
>> **precision** - permitted range of digits for month ranging from 1 to 4.

<pre><i>class</i> sqlalchemy_teradata.types.<b>INTERVAL_DAY</b>(<i>precision=None</i>)</pre>

> The Teradata INTERVAL DAY SQL type. This type identifies a field defining an interval of time in days.
>
>> **precision** - permitted range of digits for day ranging from 1 to 4.

<pre><i>class</i> sqlalchemy_teradata.types.<b>INTERVAL_DAY_TO_HOUR</b>(<i>precision=None</i>)</pre>

> The Teradata INTERVAL DAY TO HOUR SQL type. This type identifies a field defining an interval of time in days and hours.
>
>> **precision** - permitted range of digits for day ranging from 1 to 4.

<pre><i>class</i> sqlalchemy_teradata.types.<b>INTERVAL_DAY_TO_MINUTE</b>(<i>precision=None</i>)</pre>

> The Teradata INTERVAL DAY TO MINUTE SQL type. This type identifies a field defining an interval of time in days, hours, and minutes.
>
>> **precision** - permitted range of digits for day ranging from 1 to 4.

<pre><i>class</i> sqlalchemy_teradata.types.<b>INTERVAL_DAY_TO_SECOND</b>(<i>precision=None, frac_precision=None</I>)</pre>

> The Teradata INTERVAL DAY TO SECOND SQL type. This type identifies a field defining an interval of time in days, hours, minutes, and seconds.
>
>> **precision** - permitted range of digits for day ranging from 1 to 4.
>>
>> **frac_precision** - fractional_seconds_precision ranging from 0 to 6.

<pre><i>class</i> sqlalchemy_teradata.types.<b>INTERVAL_HOUR</b>(<i>precision=None</i>)</pre>

> The Teradata INTERVAL HOUR SQL type. This type identifies a field defining an interval of time in hours.
>
>> **precision** - permitted range of digits for hour ranging from 1 to 4.

<pre><i>class</i> sqlalchemy_teradata.types.<b>INTERVAL_HOUR_TO_MINUTE</b>(<i>precision=None</i>)</pre>

> The Teradata INTERVAL HOUR TO MINUTE SQL type. This type identifies a field defining an interval of time in hours and minutes.
>
>> **precision** - permitted range of digits for hour ranging from 1 to 4.

<pre><i>class</i> sqlalchemy_teradata.types.<b>INTERVAL_HOUR_TO_SECOND</b>(<i>precision=None, frac_precision=None</I>)</pre>

> The Teradata INTERVAL HOUR TO SECOND SQL type. This type identifies a field defining an interval of time in hours, minutes, and seconds.
>
>> **precision** - permitted range of digits for hour ranging from 1 to 4.
>>
>> **frac_precision** - fractional_seconds_precision ranging from 0 to 6.

<pre><i>class</i> sqlalchemy_teradata.types.<b>INTERVAL_MINUTE</b>(<i>precision=None</i>)</pre>

> The Teradata INTERVAL MINUTE SQL type. This type identifies a field defining an interval of time in minutes.
>
>> **precision** - permitted range of digits for minute ranging from 1 to 4.

<pre><i>class</i> sqlalchemy_teradata.types.<b>INTERVAL_MINUTE_TO_SECOND</b>(<i>precision=None, frac_precision=None</I>)</pre>

> The Teradata INTERVAL MINUTE TO SECOND SQL type. This type identifies a field defining an interval of time in minutes and seconds.
>
>> **precision** - permitted range of digits for minute ranging from 1 to 4.
>>
>> **frac_precision** - fractional_seconds_precision ranging from 0 to 6.

<pre><i>class</i> sqlalchemy_teradata.types.<b>INTERVAL_SECOND</b>(<i>precision=None, frac_precision=None</I>)</pre>

> The Teradata INTERVAL SECOND SQL type. This type identifies a field defining an interval of time in seconds.
>
>> **precision** - permitted range of digits for second ranging from 1 to 4.
>>
>> **frac_precision** - fractional_seconds_precision ranging from 0 to 6.

<pre><i>class</i> sqlalchemy_teradata.types.<b>PERIOD_DATE</b>(<i>format=None</i>)</pre>

> The Teradata PERIOD DATE SQL type. This type identifies a field defining a duration with a beginning and end date.
>
>> **format** - format of the date, e.g. 'yyyy-mm-dd'.

<pre><i>class</i> sqlalchemy_teradata.types.<b>PERIOD_TIME</b>(<i>format=None, frac_precision=None, timezone=False</I>)</pre>

> The Teradata PERIOD TIME SQL type. This type identifies a field defining a duration with a beginning and end time.
>
>> **format** - format of the time, e.g. 'HH:MI:SS.S(6)' and 'HH:MI:SS.S(6)Z' (with timezone).
>>
>> **frac_precision** - fractional_seconds_precision ranging from 0 to 6.
>>
>> **timezone** - true if WITH TIME ZONE, false otherwise.

<pre><i>class</i> sqlalchemy_teradata.types.<b>PERIOD_TIMESTAMP</b>(<i>format=None, frac_precision=None, timezone=False</i>)</pre>

> The Teradata PERIOD TIMESTAMP SQL type. This type identifies a field defining a duration with a beginning and end timestamp.
>
>> **format** - format of the time, e.g. 'HH:MI:SS.S(6)' and 'HH:MI:SS.S(6)Z' (with timezone).
>>
>> **frac_precision** - fractional_seconds_precision ranging from 0 to 6.
>>
>> **timezone** - true if WITH TIME ZONE, false otherwise.

#### SQLAlchemy Generic Types
##### (and their corresponding SQL types)

| Generic Type | Emitted SQL Type              |
|--------------|-------------------------------|
| BigInteger   | BIGINT                        |
| Boolean      | BYTEINT                       |
| Date         | DATE                          |
| DateTime     | TIMESTAMP                     |
| Enum         | VARCHAR                       |
| Float        | FLOAT/REAL/DOUBLE PRECISION   |
| Integer      | INTEGER                       |
| Interval     | TIMESTAMP                     |
| LargeBinary  | BLOB                          |
| Numeric      | NUMERIC/DECIMAL               |
| SmallInteger | SMALLINT                      |
| String       | VARCHAR                       |
| Text         | CLOB                          |
| Time         | TIME                          |
| Unicode      | LONG VARCHAR CHAR SET UNICODE |
| UnicodeText  | CLOB CHAR SET UNICODE         |

#### Incompatible SQL Standard Types
##### (and what you can use instead)

| Unsupported Type | Alternative Type(s) |
|------------------|---------------------|
| BINARY           | BYTE                |
| VARBINARY        | VARBYTE             |
| NUMERIC          | Numeric/DECIMAL     |
| REAL             | Float/FLOAT         |
| DATETIME         | DateTime/TIMESTAMP  |
| BOOLEAN          | Boolean/BYTEINT     |
| NCHAR            | CHAR                |
| NVARCHAR         | VARCHAR             |
| STRINGTYPE       | VARCHAR             |
| TEXT             | CLOB                |

#### Currently Unsupported Types
##### (may get support in the future)

##### Complex Data Types
- ARRAY
- JSON
- DATASET
- XML
- Geospatial Types (ST_Geometry, MBR, MBB)

##### Parameter types
- TD_ANYTYPE
- VARIANT_TYPE


## Examples

The sections above have roughly outlined the high level design of the SQLAlchemy Type API, conventions, and expected usage. Now, we shift our focus to understanding how these types are utilized in practice, especially in the context of SQLAlchemy Core and the SQL Expression Language. Specifically, we will look into some of the standard, practical use cases where these data types are most applicable. Lastly, we intend to also revisit some of the ideas abstractedly described by the preceding sections and to reframe it in a more concrete manner by illustrating a curated selection of (hopefully) elucidating examples.

### Basic Usage

Data types in SQLAlchemy are derived classes of the base `TypeEngine` class. Every data type, despite their individual idiosyncrasies--from generic types to SQL standard/multiple-vendor types alike, they are all fundamentally just extensions of the `TypeEngine`. Likewise, the `TypeEngine` class clearly delineates the behaviors and responsibilities common to all SQLAlchemy types and therefore perfectly captures the usage opportunities of such data types. We will now explore some of those use cases afforded by the `TypeEngine` and its overarching Type API by example.

As previously mentioned, any type within SQLAlchemy is just a subclass of `TypeEngine`. Take `sqlalchemy.sqltypes.Integer` for example, or `sqlalchemy_teradata.types.NUMBER`, these are both just subclasses of `TypeEngine`. More essentially, these data types are all just Python classes that can be instantiated into objects like any other.

Data types that *don't* have any attributes can be instantiated by a no-arg call to the default constructor. In the case of the Teradata `INTEGER` type, for one, we can simply instantiate it with no arguments like so:

	sqlalchemy_teradata.INTEGER()

Data types that *do* have attributes can be instantiated by passing the values of each attribute as keyword arguments to the type's constructor. So to create a Teradata `VARCHAR` type with length 10 and character set UNICODE, for example, we can just instantiate the corresponding `sqlalchemy_teradata.types.VARCHAR` class with the appropriate length and charset keyword arguments.

	sqlalchemy_teradata.VARCHAR(length=10, charset='UNICODE')

These type classes, and their instantiations thereof, don't really provide much utility on their own. In the context of SQLAlchemy Core and the SQL Expression Language, data types are really only useful when incorporated into the definition of some table schema.

In the context of database schemas, tables are defined by a list of `Columns` that each accept some set of parameters, the data type being perhaps the most important one. In the case where the type we want for our column has no additional attributes, or the default parameters are desired, the type's class can be directly passed to the Column constructor. This will create a column with that type (and with its default parameters when applicable).

	Column(‘column_name’, sqlalchemy_teradata.INTEGER)

	Column(‘column_name’, sqlalchemy_teradata.INTEGER())    # This is acceptable as well

In the parameterized case, one can simply pass an instance of the type with the specified attributes as keyword args.

	Column(‘column_name’, sqlalchemy_teradata.VARCHAR(length=10, charset='UNICODE'))

	Column(‘column_name’, sqlalchemy_teradata.VARCHAR())    # Instantiate with default parameters

Once again though, these `ColumnElements`, while they are indeed a part of the `sqlalchemy.schema` package, by themselves still don't offer us much. To actually accomplish something meaningful, like creating a table for one, we will have to collect these columns into a `Table` object that is bounded to a metadata instance. We can then instruct that metadata to emit DDL to the backend to literally create our table(s) with a call to `create_all()`. This can be done like so:

	from sqlalchemy import create_engine, MetaData, Table, Column
	import sqlalchemy_teradata as td

	td_engine = create_engine('teradata://usr:pwd@host')
	metadata = MetaData(bind=td_engine)

	table = Table('table_name', metadata,
		Column('c1', td.INTEGER),
		Column('c2', td.VARCHAR(length=10, charset='UNICODE'))
	)

	metadata.create_all()

When the `create_all()` statement is issued, SQLAlchemy will start to recursively traverse through the entire `ClauseElement` structure of each `Table` bounded to the metadata instance and programmatically compile each into its corresponding DDL. When the traversal process visits a `TypeEngine` instance, the `TypeCompiler` becomes responsible for that particular atomic  unit of compilation. For the Teradata dialect, the responsibility of data type compilation belongs specifically to the `TeradataTypeCompiler` which is a subclass of the `GenericTypeCompiler`. More generally, the dialect-specific `TypeCompiler` is responsible for compiling each type specified by a table schema; i.e. for generating the correct type and attribute SQL syntax for them. For the above example code, the following DDL would be emitted to the Teradata backend through `td_engine`:

	CREATE TABLE table_name (
		c1 INTEGER,
		c2 VARCHAR(10) CHAR SET UNICODE
	)

Naturally, the generated SQL will then be promptly executed on the backend and a new table, exactly as we have specified, would be created.

### Printing Types

You can print out SQLAlchemy data types as you would any other Python object whose class defines a `__str__` method. That being said, SQLAlchemy has some honestly pretty strange peculiarities when it comes to printing out data types so we will briefly go over some of those aspects to help avoid confusion.

Normally, if you want to print out anything in Python, you would utilize the ubiquitous `print()` function. Likewise, printing out Python objects and SQLAlchemy data types can be accomplished by a call to `print()` as well which will consequently issue a call to the underlying `__str__` implementation of that object. SQLAlchemy data types, which we reiterate are instances of `TypeEngine`, all inherit the same `__str__` method whose default behavior is to `compile()` the type. This means that the canonical string representation of a SQLAlchemy data type is that of its rendered textual SQL. For the most part this `__str__` specification is admissible, however, it becomes quite problematic for external dialect implementations. This is due to the fact that the types defined by such dialects cannot be compiled by SQLAlchemy's `GenericTypeCompiler`. When `str()` is called on such types and the `GenericTypeCompiler` attempts to render them, an exception is thrown because the `GenericTypeCompiler` simply does not know how to compile these dialect-specific data types. To successfully compile them, their corresponding dialect-specific `TypeCompiler` must be used instead.

That being said, there are a number of obvious workarounds for this. If you are in fact looking to (1) get a type's exact emitted SQL, you can explicitly call `compile()` on the type yourself. To do so on Teradata-specific data types, you must call compile with an instance of the Teradata dialect provided as an argument. This will indicate that the compilation should be handled by the `TeradataTypeCompiler` specifically:

	sqlalchemy_teradata.NUMBER(precision=38, scale=10).compile(dialect=TeradataDialect())

This corresponds to the following output:

	NUMBER(38, 10)

On the other hand, if you are looking to just (2) acquire the type's Python object representation, this can be done by a simple call to `repr()` instead of `str()` like so:

	repr(sqlalchemy_teradata.NUMBER(precision=38, scale=10))

This corresponds to the following output:

	NUMBER(precision=38, scale=10)

Now, due to the surprising difficulty that arises from `print()` throwing an exception for dialect-specific types, the Teradata dialect explicitly overrides `__str__` for all its types to circumvent this unfortunate outcome. So specifically for the Teradata data types, if you are looking to just (3) see what type name is emitted to the backend (without any of the attributes), then calling `print()` or `str()` on them directly is actually permissible and will do exactly just that:

	str(sqlalchemy_teradata.NUMBER(precision=38, scale=10))

Finally, this corresponds to the following output:

	NUMBER

To summarize, there are three distinct ways of printing out data types:

1. `str()` or `print()` to get the type name.
2. `repr()` to get the Python object representation of the type.
3. `compile()` to get the rendered textual SQL of the type along with its attributes.