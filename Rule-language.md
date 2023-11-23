[[Nemo|Home]] is controlled by programs in a simple rule language, where a *rule* is a basic "if-then" statement that describes how new information is derived from given information. For example, the following rule states that adults are persons who are at least 18 years old (the "then" part is on the left of `:-`, as is common in logic programming):

```
adult(?X) :- person(?X), age(?X,?age), ?age >= 18.
```

Rules are meaningful and can be read by humans: If you know what ```person``` and ```age``` represent in your application, then you can understand the above rule, no matter what other rules you use, which order you write them in, or how the rules may depend on the outputs of other rules. The emphasis is on what you want to do rather than how it needs to be realized on a technical level, whether you run Nemo [[as a command-line client|Nemo client]] or [[in your browser|Browser integration]]. In other words, Nemo is *fully declarative*.

In addition, Nemo integrates modern language features. You can use Unicode characters in all your data and identifiers, process URIs and abbreviate them with namespace prefixes, and load data from many file formats. This is also why Nemo deviates from the traditional Prolog-style logic programming syntax in some places.

The following page describes the main features of the Nemo rule language step by step.

## How to write basic rules

The core of Nemo is the well-known rule language Datalog (see [Wikipedia](https://en.wikipedia.org/wiki/Datalog)), which allows us to write programs (=sets of rules) like the following:

```
% Facts:
father(alice, bob).
mother(bob, carla).
father(bob, darius).

% Rules:
parent(?X, ?Y) :- mother(?X, ?Y) .
parent(?X, ?Y) :- father(?X, ?Y) .
```

***Hint:*** You can try out this example, and all the other examples below, at [Nemo's public online demo page](https://tools.iccl.inf.tu-dresden.de/nemo/). Of course, it will also work in the [[Nemo client]], if you have it installed.

Note that all statements end with a full stop `.`, whereas whitespace and linebreaks are often not important.
Anything from `%` to the end of the current line is a comment.
The first three lines are *facts* that specify some concrete data for individual elements (denoted by terms like `alice` here).
The final two lines are proper *rules* with their conclusion (aka *head*) on the left and their premise (aka *body*) on the right of `:-`.
The question mark `?` signifies *variables*, which act as placeholders for arbitrary elements. For example, the first rule says that "all mothers are parents", or more precisely:

> ?X has ?Y as a parent whenever ?X has ?Y as mother

As the final rule shows (and in agreement with real life), this is not the only way in which a parent relation can be established. 
Given the initial question mark, variables can be named as desired, so one can also use speaking names to enhance readability:

```
parent(?child, ?mother) :- mother(?child, ?mother) .
```

The scope of all variables is local to a single rule, so the names chosen in one rule are independent from the names chosen in any other rule.
Rule bodies can consist of several pre-conditions, separated by a comma (to be read as *and*):

```
ancestor(?X,?Y) :- parent(?X, ?Y) .
ancestor(?X,?Z) :- ancestor(?X, ?Y), parent(?Y, ?Z) .
ancestorOfAlice(?X) :- ancestor(alice,?X).
```

Together with the first set of rules above, this program then computes all ancestors, and selects those
that belong to `alice`. Note that the computation of ancestors is recursive (ancestor facts may entail further ancestor facts).
Nemo makes sure that each fact is derived only once (even if there are several reasons for it to be there). In particular, this guarantees that basic programs like the above are not in danger of running forever, even if recursive rules are used.

## How to write names and data values

Before diving into further expressive features, it is useful to know how to write names of *predicates* (such as `ancestor` above) and *variables*, and what kind of data values are supported.

- **Predicates** are used to organize data in your knowledge base. For example, in the fact `mother(bob, carla).`, the predicate `mother` specifies the intended relationship, whereas the constant values `bob` and `carla` denote concrete elements that stand in this relation.
- **Data values** or **constants** denote individual elements. They can be mere names (such as `alice`) or values of datatypes such as integer, string, or some kind of floating point number.

There are three basic forms for predicate names and abstract constant names in Nemo:
- `alice`, `mother`: Simple string names that can start with a letter and that may also contain numbers or `_`
- `<http://www.wikidata.org/entity/Q1172264>`: Complete [IRIs](https://en.wikipedia.org/wiki/Internationalized_Resource_Identifier) of whatever form IRIs are allowed to take (this is not limited to URLs but can also be something like <tel:+12-3456-789>, and is not restricted to existing protocols like `http` or `tel`).
- `wikidata:Q1172264`: A prefixed name that abbreviates a long IRI. For this to work, the prefix must have been declared in the file, for example like this:
  ```
  @prefix wikidata: <http://www.wikidata.org/entity/> .
  ```

Internally, Nemo treats all of these as IRIs. Prefixed names are expanded by concatenating prefix and local name (so `wikidata:Q1172264` would be another way of writing `<http://www.wikidata.org/entity/Q1172264>`, and simple string names are interpreted as *relative* IRIs (so `alice` would be another way of writing `<alice>`). You can write your predicate names and constants as you prefer, or use own prefixes as a mere way of adding some "namespaces" to your identifiers.

The syntax of values for concrete datatypes such as `string` or `integer` is explained below.

## Overview of advanced features

Nemo's rule language extends the basic Datalog features explained above in a number of ways. Details are explained in the following sections. First, however, we give an overview of the main additional capabilities of Nemo's rules:

* Loading data from files in various formats
* Datatypes (such as integer, float, or string) and related functions and predicates
* *Negation* in rule bodies to check for pre-conditions that do not hold (*stratified*: facts are not allowed to recursively depend on their own negation)
* *Value creation* with *existential rules*

## Working with external data

Nemo allows importing external data files as predicates. The general syntax for this is as follows:
```
@import triples[3]: turtle{resource = "path/to/file.ttl"} .
```

Here, `triples` denotes the predicate that is imported, `3` is the
arity, `turtle` is the file format, and `path/to/file.ttl` is the path
to the external data file. Several variations are possible:
* The `resource` can also be an IRI (`resource = <http://example.org/triples>`), optionally using defined prefixes (`resource = eg:triples`).
* Instead of specifying the arity numerically, a list of *datatypes* (see below) can be given, e.g., `predicate[any,string,integer]`.
* Currently, two families of file formats are supported: delimiter-separated values (`dsv`) and RDF (`rdf`).
* For `dsv`, the delimiter character needs to be specified, e.g., `dsv{resource = "…", delimiter = ";"}` for semicolon-separated values. As shortcuts, `csv` (comma-separated values) and `tsv` (tab-separated values) have appropriate delimiters already defined: `csv{resource = "…"}`.
* For `rdf`, the appropriate parser is chosen based on the file extension in the resource name. Alternatively, any of the supported formats (`ntriples`, `turtle`, `rdfxml`, `nquads`, and `trig`) can be used instead. An optional `base` for resolving relative IRIs can be specified, e.g., `turtle{resource = "…", base = <http://example.org/>}`.
* If the data file is gzip-compressed, it will be decompressed transparently by Nemo.

## Writing results to files

With the `--save-results` option, Nemo can write the inferred predicates as `csv` files. By default, every IDB predicate (i.e., any predicate ocurring in the head of a rule) is exported. Using `@output` declarations, this can be narrowed to only some predicates: `@output predicate[2] .` Different outut formats are available using `@export predicate[2]: csv{resource = "path/to/file.csv"} .`, which accepts the same parameters as `@import`.

## Datatypes

Nemo supports various *datatypes*, which denote specific sets of values that Nemo can handle. By default, all data is of type `any`, which simply means that any kind of data value is allowed. More specific datatypes such as `integer` or `string` can be useful in several ways:
- Specifying a datatype for data that is loaded from sources (such as files) ensures that only such data is loaded. The loader will make an effort to interpret inputs as values of the requested type, and it will ignore data that does not fit.
- More specific data can often be handled more efficiently, saving time and memory.
- Some built-in functions may only be available for certain datatypes (such as arithmetic operations for numbers).
- More specific datatypes can help to resolve ambiguities when using shortcut notation (such as whether `42` refers to that exact integer or an approximation of a floating point value).

Nemo assigns datatypes to each argument of a predicate, and it will do its best to infer what datatype is needed in each place even if you do not declare this. However, for data from external sources, a datatype declaration is often necessary, since Nemo cannot know what it will find in a file until it has read all of it. You can declare the datatype of the arguments of a predicate with the special directive `@declare`, like in this example:
```
@declare age(any,integer) .
```
The default declaration for most predicates is using `any` in all places. Datatypes supported so far are:
- `integer`: integer numbers (of unspecified size, but currently limited to (un)signed 64bit)
- `string`: Unicode strings
- `float64`: 64bit ("double precision") floating point numbers
- `any`: any value supported in Nemo, including IRIs and all values of all aforementioned types

Nemo supports some shortcuts to denote values of common datatypes:
- **Strings** are written in single quotes, as in `"Hello world!"`. Note that strings are always different from IRIs (and anything that Nemo reads as IRI), for example `"bob"` is different from `bob` (which corresponds to `<bob>`).
- **Numbers** are written in the usual decimal notation, as in `42` or `3.6`. Nemo supports different (sometimes incompatible) numerical datatypes, such as `integer` and `float64`, and the interpretation of an input like `3.6` (and whether it is allowed at all) will depend on that type. In places where several (distinct) models of numbers are supported, values without decimal point are interpreted as integers and values with decimal point as float64. 

  *TODO: This is not exactly what is implemented in 0.2.0. Needs update once type inference is reworked.*

Besides the shortcuts, values of specific datatypes can always be written in an explicit, long format that leaves no ambiguity about what is meant. We use the syntax of *datatype literals* in the W3C standard RDF, which are written as `"string value"^^<datatypeIri>`. For example, we can use [XML Schema datatypes](https://www.w3.org/TR/xmlschema-2/) as follows:
```
"42"^^<http://www.w3.org/2001/XMLSchema#integer>  % the integer 42, which could also be written in short form
"42"^^<http://www.w3.org/2001/XMLSchema#double>   % the float64 42, which could also be written as 42.0
"2023-06-19"^^<http://www.w3.org/2001/XMLSchema#date> % a Gregorian data without a specific time
```
When using this form, it is a good idea to abbreviate the longish datatype IRIs with a prefix, for example:
```
@prefix xsd:<http://www.w3.org/2001/XMLSchema#> .

birthdate(alice, "1852-05-04"^^xsd:integer) .
```

*TODO: List all specifically supported datatype IRIs somewhere.* 

## Negation

*todo*

## Existential rules

*todo*

## Aggregates

### Reference

Aggregates can be used in head atoms of Nemo rules. Aggrates are computed after the evalutating body of a rule (e.g. arithmetic operations). Currently, there is a maximum of one aggregate per rule.

The following aggregate functions are available:

-   `#count(?A, ?D1, ?D2, ?D3, ..., ?DN)`: count of distinct tuple values `(?A, ?D1, ?D2, ?D3, ..., ?DN)`. The aggregated variable is required, the distict variables are optional.
-   `#min(?A)`: minimum numerical value
-   `#max(?A)`: minimum numerical value
-   `#sum(?A, ?D1, ?D2, ?D3, ..., ?DN)`: sum of the numberical values of only the first component of distinct tuple values `(?A, ?D1, ?D2, ?D3, ..., ?DN)`. The aggregated variable is required, the distict variables are optional. The distict variables allow to sum up the value of the aggregated variable multiple times, exactly once for ever combination of distinct variable values that are matched.

### Usage

#### Most basic form

Aggregates allow you to combine multiple tuples into one. This is done by computing a function, such as min, max, sum or count, over a body variable of a rule. In general, they are similar to how aggregate functions work in SQL:

```
# ID and department, and salary
employee(1, "IT", 40) .
employee(2, "Sales", 50) .
employee(3, "Sales", 30) .

departmentCount(#count(?DEPARTMENT)) :- employee(?ID, ?DEPARTMENT, ?SALARY). # This infers the fact `departmentCount(2)`
```

#### Group-by variables

All variables that you use outside of aggregates in the head will implicitly become group-by variables:

```
sumOfsalariesByDepartment(?DEPARTMENT, #sum(?SALARY)) :- employee(?ID, ?DEPARTMENT, ?SALARY). # This infers the facts `sumOfsalariesByDepartment("IT", 40)` and `sumOfsalariesByDepartment("Sales", 80)`
```

#### Distrinct variables

*todo*

## Currently undocumented

Besides the TODOs above, there are some more things that are not mentioned anywhere yet:
* Output directives
