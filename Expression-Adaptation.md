## Introduction
When an operation over SQLAlchemy `Column`s is evaluated, the resulting expression is a `ClauseElement` object capturing the specifics of the operation being performed. For arithmetic operations, the resultant `ClauseElement` is an instance of `BinaryExpression` which has, among other crucial pieces of metadata, a `.type` field manifesting the type of the expression as a whole. How does SQLAlchemy infer what value the `.type` field of these SQL expression elements should be especially when their underlying expressions can involve any number of operations over `Column`s of arbitrary data types? Furthermore, exactly how is the overloaded operation over `Column`s defined by SQLAlchemy in the first place? As you may have already guessed, it just so happens that these two questions are inexplicably linked. The answer to both, in fact, lies in a SQLAlchemy concept that we will refer to as 'expression adaptation'. This article will explore some of the key ideas proposed by this 'expression adaptation' scheme through examining how each of its steps contributes to the resulting expression supplied to the end user. Additionally, the later sections will attempt to develop an understanding for how the Teradata dialect exercises the features of this component of the Type API.


## A Simple Example
To start off, let's consider a simple example to illustrate what we're talking about:

    c1 = Column('c1', sqlalchemy_teradata.INTEGER)
    c2 = Column('c2', sqlalchemy_teradata.FLOAT)

    binary_expr = c1 + c2

    print(type(binary_expr))
    print(type(binary_expr.type))

The above code segment should produce as output the following:

    <class 'sqlalchemy.sql.elements.BinaryExpression'>
    <class 'sqlalchemy_teradata.types.FLOAT'>

With the above formulation in mind, we can concretely frame the inquiries that were stated earlier like so:

- What happens when you add an `INTEGER` `Column` to a `FLOAT` `Column` in SQLAlchemy?
- How does SQLAlchemy figure out the type (the value of the `.type` field) of the `BinaryExpression` that results from adding an `INTEGER` column to a `FLOAT` column?

We may even begin to wonder why it is that the expression's type is `FLOAT` and not `INTEGER` or even `DECIMAL` or literally anything else? These questions motivate us to take a closer look at how SQLAlchemy arrives at its conclusion. Indeed, understanding the process behind how SQLAlchemy is able to evaluate our very simple statement, an arithmetic operation over SQLAlchemy `Column`s, to a structured, semantically-rich `BinaryExpression` object which can later be compiled into textual SQL will be the focus of the upcoming section.


## The Details
The process that we refer to by the term 'expression adaptation' encapsulates a specific sequence of method calls that is invoked whenever an operation over SQLAlchemy `Column`s is evaluated. The scope of this process is actually quite broad with the procedure itself being defined over a diverse array of database operations. Because the code paths can differ ever so slightly from one operation to the next, we will choose to limit the scope of our discussion to the more narrow case covering arithmetic operations. Even so, the call stack induced by SQLAlchemy when handling such arithmetic operations over `Column` objects can still be quite confusing and difficult to wrap your head around. Therefore, to get an idea for what is really happening, we are going to carefully trace through the entire process, step by step, and see how each component of the call stack plays into the instantiation of the final `BinaryExpression`. To that end, the example presented earlier will be central to our analysis.

Recalling the previous example, we have an addition operation over SQLAlchemy `Column`s of type `INTEGER` and `FLOAT` evaluating to a `BinaryExpression` of type `FLOAT`. We will come to realize that before this final `BinaryExpression` instance is retrieved, a substantial number of method calls are made to infer its properties beforehand. To start off, we are particularly interested in what happens immediately after the `c1 + c2` instruction gets executed; this starting point leads us to the overloaded Python `+` operator. In order to enable custom arithmetic operations over its `Column` constructs, SQLAlchemy follows conventional Pythonic operator overloading by overriding the various `__op__` methods in its `ColumnOperator` class. This `ColumnOperator` class acts as the base for all `Column` objects and, as such, the behavior of `c1 + c2` is determined entirely by the definition of the `__add__` method implemented by `ColumnOperator`. As it turns out, the implementations of these `__op__` methods simply redirect incoming calls to a certain `operate` method, passing to it the other operand along with the operator function. Looking through the source code we will find that this `operate` method first gets declared in `ColumnOperator` but its actual implementation is provided by the `TypeEngine` class. This `TypeEngine` default implementation is inherited by most data types and employs an `operator_lookup` dictionary defined in `sqlalchemy.sql.default_comparator` to map the set of available operators to corresponding helper functions based on the type of the operation being performed. These helper functions exist to handle the actual instantiation of the various SQL expression elements and therefore rightly differs across different classes of operators. In our example, the `add` operator corresponds to the `_binary_operate` method which is responsible for instantiating `BinaryExpression`. Here is precisely where the process diverges; for other classes of operators, e.g. unary operators, the `operator_lookup` table will certainly map to a different function call and henceforth exhibit a different line of logic.

Disregarding these diverging avenues, we can resume tracing through our particular example starting with what `_binary_operate` will do next. As `_binary_operate` is responsible for actually instantiating the `BinaryExpression`, it will first and foremost need to figure out what arguments to pass to the `BinaryExpression` constructor. The relevant parameters for this particular constructor are as follows: `left`, the left operand, `right`, the right operand, and `operator` and `result_type`, the operator and type of the resulting `BinaryExpression` respectively. From the beginning of the call, `_binary_operate` is already well aware of what both operands for the resulting `BinaryExpression` should be and therefore needs only to infer the remaining operator and type arguments. To obtain these crucial pieces of missing information, `_binary_operate` makes an important call to the left operand's `.comparator._adapt_expression` method. As the dot notation suggests, the `_adapt_expression` method is a part of the `Comparator` inner class of `TypeEngine`. The `TypeEngine`'s '`Comparator`, or equivalently referred to as `comparator_factory`, encapsulates the type-specific adaptation logic of that `TypeEngine` subclass. In fact, the `Comparator`'s '`_adapt_expression` method describes precisely what operator and type the resulting SQL expression elements involving that `TypeEngine` (as the left operand) will have. In the context of this example, it tells `_binary_operate` what `operator` and `result_type` arguments to pass to the `BinaryExpression` constructor. The default implementation of `_adapt_expression` provided by `TypeEngine` is quite basic and simply returns the left operand's type along with the operator that was passed in. Other SQLAlchemy types including numerics like `Integer` and `Float` override this `Comparator` to perform more interesting type adaptation. Likewise for Teradata types, the Teradata dialect overrides the `Comparator` inner class in all its derived type classes. Indeed, the Teradata dialect manages to inject its own expression adaptation logic by overriding the `Comparator` inner class and its corresponding `_adapt_expression` method.

From this point, the specific behavior of how the expression types and operators are inferred is entirely implementation dependent. Dialect implementers can freely choose to override `Comparator` and `_adapt_expression` in their own way to customize how operations over their data types are interpreted. For Teradata data types, the `_adapt_expression` method invokes the `TeradataExpressionAdapter` to produce a type and operator for the resulting `BinaryExpression`. The particular logic and design of the `TeradataExpressionAdapter` is quite unique to our dialect and therefore its discussion will be deferred to a separate section entirely. For now though, it is sufficient to understand that the `_adapt_expression` method relies on the `TeradataExpressionAdapter` and that the `TeradataExpressionAdapter` is capable of executing logic to figure out the type and operator of the resulting `BinaryExpression` for `_adapt_expression`. Going back to our example, we can see that the `TeradataExpressionAdapter` is able to correctly infer that an addition between `Column`s of type `INTEGER` and `FLOAT` should yield a `BinaryExpression` of type `FLOAT` and operator `add`. Once `_binary_operate` receives these values back from `_adapt_expression`, it will instantiate `BinaryExpression` according to its now complete knowledge of the left operand, right operand, operator, and resulting expression type. Finally, this `BinaryExpression` instance will be propagated back through the entirety of the call stack until it reaches the root `__add__` call and is returned as the resulting SQL expression element embodying the original expression. That's it--that is exactly how we end up with a `BinaryExpression` of `.type` `FLOAT` and operator `add` from evaluating `c1 + c2` in the example above.

Understandably, the lengthy explanation above may have been a bit hard to follow so a visual component has been included to (hopefully) help illustrate the process:

<p align="center"> 
<img src="https://raw.githubusercontent.com/wiskojo/sqlalchemy-teradata/dev/wiki_page_resources/res/BinaryExpression%20Adaptation%20Flow%20Chart.png">
</p>

The flow chart on the right gives the sequence of instructions executed by the 'expression adaptation' procedure with each node's horizontal position roughly translating to that instruction's depth into the call stack. The nodes of the diagram on the left vertically align with the nodes of the flow chart on the right with each indicating what module the instruction directly to its right is located in.


## A Different Example
Now that we've seen what happens when operations over `Column`s are evaluated, we will consider a slightly different case with operations between Python literals and SQLAlchemy `Column`s:

    import sqlalchemy_teradata as sqlalch_td

    c1 = Column('c1', sqlalch_td.INTEGER)

    binary_expr = c1 + 10.1

    print(type(binary_expr))
    print(type(binary_expr.type))

The above code segment should produce the same output as the first example:

    <class 'sqlalchemy.sql.elements.BinaryExpression'>
    <class 'sqlalchemy_teradata.types.FLOAT'>

We can frame our original questions in the context of this new example as follows:

- What happens when you add an `INTEGER` `Column` to a Python float value in SQLAlchemy?
- How does SQLAlchemy figure out the type (the value of the `.type` field) of the `BinaryExpression` that results from adding an `INTEGER` column to a Python float value?

In answering these questions, we will come to realize that the 'expression adaptation' process involving literals is very much the same as what has already been described, but with just one additional step.


## Literal Coercion
As just alluded to, the adaptation process for operations between Python literals and SQLAlchemy `Column`s overlaps with much of what we have already discussed in detail. Indeed, the only difference is in the execution of an additional, initial step that coerces Python literals into their corresponding SQLAlchemy types. Essentially, before the 'expression adaptation' process can be carried out, SQLAlchemy will first coerce any literal Python operand into a `BindParameter` with a `.type_` field corresponding to the SQLAlchemy data type that the literal should be interpreted as. For defining this coercion logic, The SQLAlchemy Type API exposes the `coerce_compared_value` method. The default implementation of this method provided by `TypeEngine` takes the fairly conservative approach of mapping a selection of Python types to corresponding generic SQLAlchemy data types. For instance, a Python integer value like `10` would be mapped to the generic SQLAlchemy type `Integer`. By overriding this method, dialects can provide custom literal type mappings that are more closely aligned with their database types. The Teradata dialect does exactly this in all its derived type classes to provide Teradata specific interpretation for a set of supported Python types. Specifically, the mapping defined by the Teradata dialect is strictly as follows:

| Python Type                     | Teradata Data Type |
|---------------------------------|--------------------|
| int                             | INTEGER            |
| float                           | FLOAT              |
| bytes                           | BYTE               |
| str                             | VARCHAR            |
| decimal.Decimal                 | DECIMAL            |
| datetime.date                   | DATE               |
| datetime.datetime               | TIMESTAMP          |
| datetime.time                   | TIME               |
| teradata.datatypes.Interval     | INTERVAL_*         |
| teradata.datatypes.Period (WIP) | PERIOD_*           |

Returning to the example at hand, we can now refer to the table above and see that when compared against Teradata types, the Python float operand of `10.1` will be coerced into a Teradata `FLOAT` by `coerce_compared_value`. After this coercion, as far as SQLAlchemy's 'expression adaptation' procedure is concerned, the operation of `c1 + 10.1` will effectively behave the same as an operation over two `Column`s, `c1 + c2`, where the type of `c1` is `INTEGER` and `c2` is `FLOAT`. As such, the adaptation process will henceforth proceed entirely as already discussed with `c1`'s type's `_adapt_expression` eventually being called and so on. It should come as no surprise now that the second example produces exactly the same outcome as the first.


## Type Inference with the Teradata Dialect
As previously explained, the notion of 'expression adaptation' in SQLAlchemy can be described as a mechanism baked into the Type API for inferring the properties of SQL expression elements generated from operations over `Column`s. The Teradata dialect overrides and extends on this capability to offer accurate type inference at the application level. What is referred to as type inference in this context is strictly the ability to correctly deduce the resulting types of `BinaryExpression`s involving arithmetic operations over Teradata data types, in SQLAlchemy. For this to be possible, we will first need to come to an agreement on what the ground truth for such type interactions should be. In the case of the Teradata dialect, our formulation of ground truth stems from the realization that when any operation over `Column`s or literals is emitted to the database, the values of the result set are all instances of some data type of the underlying backend. Let's consider the following `SELECT` operation to illustrate this insight:

    SELECT c1 + c2 FROM table_test

Even if we're only concerned with the actual values that this `SELECT` query will return, we should nevertheless recognize that these values were unmistakably processed by the underlying database and therefore must each be associated with a data type of that database. In SQLAlchemy when the `ResultProxy` of the above query is returned, much of this database-level type metadata has already been abstracted away. Fortunately, we can explicitly recover this information by creating a table (or view) from the query like so:

    CREATE TABLE combined_table_test AS (SELECT c1 + c2 AS sum_c1_c2 FROM table_test) WITH NO DATA

Then when we query the metadata of the resulting `combined_table_test` like so:

    SELECT * FROM DBC.ColumnsV WHERE TableName=combined_table_test

We should see that the database indeed assigns a type to the resulting `sum_c1_c2` column. In the example above if `c1` had type `INTEGER` and `c2` had type `FLOAT`, we would get back a column of type `FLOAT`. If instead `c1` was a `DECIMAL` and `c2` was a `NUMBER`, then we should get back a `NUMBER` column. These resulting types are defined entirely by how the operations over those types are defined on the backend and doesn't have anything to do with the specific mechanics of SQLAlchemy. Nevertheless, it can be beneficial for end-users to have access to this type information within SQLAlchemy and especially without having to explicitly query from the database.

By exposing key methods of the 'expression adaptation' process, SQLAlchemy provides the necessary facilities to achieve this inference functionality. Specifically, the `.type` field of SQL expression elements such as `BinaryExpression` provide an appropriate locus for which we can embed our type inference information. That being said, the Teradata dialect's 'type inference' capabilities simply ensure that the `.type` field of any arithmetic `BinaryExpression` over Teradata data types will precisely match the native SQL type produced by the backend. We should note that this guarantee only holds when the operation is well-defined. For certain operations over Teradata data types that do not correspond to valid operations on the backend, the `.type` field will nonetheless be an instance of some Teradata type, but that type will convey no meaningful information about the underlying operation. Likewise, for operations over Teradata and generic SQLAlchemy types, the inference is not well-defined either and the `.type` field of these SQL expression elements should not be considered significant. Apart from these cases, the types of all arithmetic operations over Teradata data types should be accurately represented by the `.type` field of their associated `BinaryExpression`.

### The TeradataExpressionAdapter
The `TeradataExpressionAdapter` is the module that is actually responsible for doing type computation. Specifically, it embeds the logic for figuring out what the type and operator of resulting SQL expression elements should be for any combination of arithmetic operations over Teradata types. The current implementation does so by employing different strategies (implementations of the `_AdaptStrategy` interface) depending on the operands' types. For operations involving at least one `INTERVAL` typed operand, the `adapt` method of `_IntervalRuleStrategy` is invoked to perform the type computation. Operations over `INTERVAL` data types exhibit consistent type inference patterns which allows their type mapping to be compactly encoded as a set of well-defined rules. As the name suggests, `_IntervalRuleStrategy` does precisely this and employs a predefined sequence of rules for carrying out its type computation. The exact nature of this computation will not be discussed here. For those who are interested in such details, the source code of `_IntervalRuleStrategy` along with the provided inline comments there should prove a useful resource. In general though the resulting types of arithmetic operations involving Teradata data types do not really express consistent patterns as in the case involving `INTERVAL`s. As such, for arithmetic operations over all other types, the more general `_LookupStrategy` is employed. This strategy relies on hashing into a lookup table with the left operand, right operand, and operator to figure out what the resulting expression's type should be. If the hardcoded table does not contain the particular combination of operands and operator, the default behavior is to simply return the type of the left operand. This general lookup table, along with the default behavior which just returns the left operand's type comprehensively encodes the most general possible type interaction behavior as defined by the Teradata database; i.e. without any data in each column, the operations executed over such columns yields the most general interpretation of the resulting expression types (sans any data-dependent type interactions). With these two adaptation strategies, the `TeradataExpressionAdapter` is the core of what makes it possible to infer the resulting types of arithmetic SQL operations over Teradata data types entirely in SQLAlchemy.

A UML diagram of the Teradata dialect's type hierarchy including the `TeradataExpressionAdapter` is presented below:

<p align="center"> 
<img src="https://raw.githubusercontent.com/wiskojo/sqlalchemy-teradata/dev/wiki_page_resources/res/TeradataExpressionAdapter%20UML.png">
</p>