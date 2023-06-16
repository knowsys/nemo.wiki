[[Nemo|Nemo documentation]] is controlled by programs in a simple rule language, where a *rule* is a basic "if-then" statement that describes how new information is derived from given information. For example, the following rule states that adults are persons who are at least 18 years old (the "then" part is on the left of `:-`, as is common in logic programming):

```
adult(?X) :- person(?X), age(?X,?age), ?age >= 18.
```

Rules are meaningful and can be read by humans: If you know what ```person``` and ```age``` represent in your application, then you can understand the above rule, no matter what other rules you use, which order you write them in, or how the rules may depend on the outputs of other rules. The emphasis is on what you want to do rather than how it needs to be realized on a technical level, whether you run Nemo [[as a command-line client|Nemo client]] or [[in your browser|browser integration]]. In other words, Nemo is *fully declarative*.

In addition, Nemo integrates modern language features. You can use Unicode characters in all your data and identifiers, process URIs and abbreviate them with namespace prefixes, and load data from many file formats. This is also why Nemo deviates from the traditional Prolog-style logic programming syntax in some places.

The following page describes the main features of the Nemo rule language step by step.

## Writing basic rules

The core of Nemo is the well-known rule language Datalog (see [Wikipedia](https://en.wikipedia.org/wiki/Datalog)), which allows us to write programs (=sets of rules) like the following:

```
father(alice, bob).
mother(bob, carla).
father(bob, darius).

parent(?X, ?Y) :- mother(?X, ?Y) .
parent(?X, ?Y) :- father(?X, ?Y) .
```

***Hint:*** You can try out this example, and all the other examples below, at [Nemo's public online demo page](https://tools.iccl.inf.tu-dresden.de/nemo/). Of course, it will also work in the [[Nemo client]], if you have it installed.

Note that all statements end with a full stop `.`, whereas whitespace and linebreaks are often not important.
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

## Overview of advanced features

Nemo's rule language extends the basic Datalog features explained above in a number of ways. Details are explained in the following sections. First, however, we give an overview of the main additional capabilities of Nemo's rules:

* Loading data from files in various formats
* Datatypes (such as integer, float, or string) and related functions and predicates
* *Negation* in rule bodies to check for pre-conditions that do not hold (*stratified*: facts are not allowed to recursively depend on their own negation)
* *Value creation* with *existential rules*

## Data sources

*todo*

## Datatypes

*todo*

## Negation

*todo*

## Existential rules

*todo*

## Currently undocumented

Besides the TODOs above, there are some more things that are not mentioned anywhere yet:
* Prefix declarations
* Output directives
