Bisignatured Bipatterns
==========================

.. author:: Viktor WW
.. date-accepted:: 
.. ticket-url:: 
.. implemented:: 
.. highlight:: haskell
.. header:: This proposal is `discussed at this pull request <https://github.com/ghc-proposals/ghc-proposals/pull/792>`_.
.. sectnum::
.. contents::

This proposal unblocks implementation of bi-signatures for Bidirectional patterns.
::

    pattern P :: t1
    pattern P ... <- some_expr_in
      where 
        pattern P :: t2
        P ...  = some_expr_out

Also, we could unpin pattern signatures from pattern declarations.


Motivation
----------

We also wish for the already Accepted 42nd Proposal `Pattern synonym construction function signatures
<https://github.com/ghc-proposals/ghc-proposals/blob/master/proposals/0042-bidir-constr-sigs.rst>`__ 
unblocking for the implementation.
::

    pattern P4 ::  t1 -> t2 -> ... -> tN -> t
    pattern P4 ... <- some_expr_in
      where 
        pattern P4 :: t1 -> t2 -> ... -> tN -> t   -- optional
        P4 ...  = some_expr_out

Implementation of 42nd Proposal
was blocked mostly due to ... lack of volunteers/inactivity for more than 10 years!

But it has plenty of **unresolved questions**.

This proposal resolves them and makes it a bit easier to implement 
the 42nd Proposal more easily and clearly.

Original Motivation
~~~~~~~~~~~~~~~~~~~~

Pattern synonyms can have type signatures expressing the constraints *required*
to match and the constraints *provided* by matching. These signatures seem to
express the types involved in pattern matching quite well.

*Bidirectional* patterns add another feature: they allow the pattern synonym to
be used to *construct* values using a definition provided in a `where` clause.
Unfortunately, it seems somewhat less attention was paid to the typing need of
this element. Today, the "smart constructor" defined in the `where` clause is
given the same type signature as the pattern, and the *union* of the required
and provided constraints. This turns out to be wrong in both directions.

The documentation on pattern synonyms offers one direction this is wrong:
something like numeric literal pattern matching. To use a numeric literal
as a *value*, the desired type must be an instance of `Num`. To use it in
a *pattern*, the desired type must be an instance of both `Num` and `Eq`.
It is impossible to express such requirements with pattern synonyms. Suppose
we wanted to name numbers, like `Zero`.

.. code-block:: haskell

    pattern Zero :: (Num a, Eq a) => a
    pattern Zero <- ((== 0) -> True)
      where
        Zero = 0

The trouble in this case is that the `Eq` constraint from the pattern
"infects" the constructor. So if I have a number type I can't test for
equality, I can't use `Zero` to construct it.

One good example in the other direction is provided by Edward Yang's `nf`
package, where we have

.. code-block:: haskell

    newtype NF a = UnsafeNF a

    makeNF :: NFData a => a -> NF a
    makeNF a = a `deepseq` UnsafeNF a

    getNF :: NF a -> a
    getNF (MkNF a) = a

We have a pattern synonym `NF` to work with this type conveniently.

.. code-block:: haskell

    pattern NF :: NFData a => a -> NF a
    pattern NF a <- UnsafeNF a where
      NF a = a `deepseq` UnsafeNF a

The smart constructor `NF` has exactly the right type (the same as `makeNF`).
But the pattern synonym has an overly stringent "requires" constraint.
We have absolutely no need for any constraints when matching, but we are
forced to include an `NFData` constraint there to allow the smart constructor
to get it.

Allow a type signature for the construction function in a bidirectional
pattern synonym to appear within the same `where` clause:

.. code-block:: haskell

    pattern Zero :: (Num a, Eq a) => a
    pattern Zero <- ((== 0) -> True)
      where
        Zero :: Num a => a
        Zero = 0

    pattern NF :: a -> NF a
    pattern NF a <- UnsafeNF a where
      NF :: NFData a => a -> NF a
      NF a = a `deepseq` UnsafeNF a

The type signature for the construction function must be the same as the
pattern signature, except for its constraints. Whereas Peyton Jones suggested
that the constraints provided by the pattern should be implied by the
constraints on the constructor, we do not make such a demand; in rare cases it
can be invaluable to violate it. For example, we could write

.. code-block:: haskell

    pattern TR :: () => Typeable a => TypeRep a -> SomeTypeRep
    pattern TR t <- ... where
      TR :: TypeRep a -> SomeTypeRep
      TR t = ...

using the ``withTypeable`` function to obtain the necessary ``Typeable``
dictionary.

When the construction function has no signature, there are several possible
options, none of which is perfect. For the sake of compatibility with GHC 8.0
and 8.2, the default will continue to be the pattern signature with the union
of the provided and required pattern constraints.

Unpinned Pattern-Synonyms Signatures from declaration
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

It is not defined whether pattern **signatures** 
*are pinned or unpinned* to pattern **declarations** 
in the description of the ``PatternSynonyms`` extension.

Right now, pattern signatures *are de facto pinned* to pattern declarations.
But this relation is not uniform: most non-embedded item signatures 
are unpinned from item declarations.

We wish to clarify this by adding an expected **unpinning** rule.


Proposed Change Specification
-----------------------------

Alternate naming of Pattern Synonyms
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This proposal suggests to give an additional name to "Pattern Synonyms".
We call them "DataLike Patterns". 

Why?

#. "Pattern Synonyms" sounds like "synonyms to patterns", even most the time they are synonyms to data constructors.
#. Is "synonym to pattern" also a pattern? If yes (and this is true), why do we not call them just "patterns"?
#. How to distinguish "patterns", which are pattern-synonyms, from "patterns", which are not?

Renaming Bidirectional DataLike Patterns
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This proposal suggests the following renaming:

- from "Inferred Bidirectional Pattern" to "Symmetric [Bidirectional] Pattern",
  because Pattern Construction and Destruction have the same signature
- from "Explicit Bidirectional Pattern" to "Asymmetric [Bidirectional] Pattern",
  because Pattern Construction and Destruction could have (and often have) different signatures

Why? Because of wrong naming. Right now, by convention, the names of Bidirectional Patterns are:

- Inferred Bidirectional Pattern, but it is unclear what is inferred
- Explicit Bidirectional Pattern, but it is unclear what is non-explicit in the "Inferred" pattern

Since there are no other "symmetric" and "asymmetric" patterns, the term "bidirectional" is redundant in the naming.

Naming Signatures for DataLike Patterns
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

For Asymmetric Bidirectional Pattern, we name signatures:

- "Left-Handed Signature", same as "Obversed Signature", same as "Pattern-Deconstructor Signature" 
  for the first signature (which is before the ``where`` clause),
  which is connected to Pattern declaration with ``<-`` mark 
  for Deconstruction as Pattern role.
- "Right-Handed Signature", same as "Reversed Signature", same as "Pattern-Constructor Signature"  
  for the second signature (which is after the ``where`` clause),
  which is connected to Pattern declaration with ``=`` (instead of ``->``) mark 
  for Construction as Expression role.

For the Symmetric Bidirectional Pattern, we call the signature "Both-Handed Signature" 
(because Left-Handed Signature is the same as Right-Handed Signature),
which is connected to Pattern declaration with ``=`` mark 
for both Deconstruction as Pattern role AND Construction as Expression role.

For the Unidirectional Pattern, we call the signature "Left-Handed Signature"
or "One-Handed Signature" (because it doesn't have a Right-Handed Signature),
which is connected to Pattern declaration with ``<-`` mark 
for Deconstruction as Pattern role.

Unpinned Pattern-Synonyms Signatures from declaration
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

We clarify that in the ``PatternSynonyms`` extension, 
pattern-synonym signatures are **unpinned** from pattern-synonym declarations. 

Changes for Reverse signatures
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#. We make the format for Reverse Signature the same as for Obverse Signature
   with a mandatory ``pattern`` keyword at the beginning of the signature.

   The accepted 42nd proposal specifies *different* formats for obverse and reverse signatures,
   so we change and simplify to just 1 unified format for signatures
   ::

    -- Asymmetric Bidirectional Pattern Synonym
    -- optional Obverse Signature
    pattern Double :: (Eq a) |- a -> (a, a)
    pattern Double a (fromUniTuple -> Just a)
      where
        -- optional Reverse Signature
        pattern Double :: a -> (a, a)
        --   ^
        -- mandatory keyword "pattern" here
        Double a = (a, a)

#. We make Reverse Signature for Asymmetric Bidirectional Patterns optionally explicit.

   Right now, Asymmetric Bidirectional Pattern has an optional obverse signature 
   and always inferred reverse signature, and by this proposal, 
   both obverse and reverse signatures are optional.
   That means we choose "Alternative 1" from the Accepted 42nd proposal:
   the compiler tries to infer Reverse Signature when it is omitted.

#. We add the following limitations for Reverse Signature relative to the Obverse one:

   - Obverse and Reverse signatures must have the same number of inputs (same amount of ``->`` )

   - Every input must have the same or equal type and kind

   - The output type for both signatures must also be the same or equal

   - Constraints could be different

Optional explicitly directional Signatures
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Despite the 42nd Proposal, we add optional explicit direction marks 
to Signatures just after the ``pattern`` keyword :
::

    -- Unidirectional DataLike Pattern
    --    optional mark "<-" here
    --       v
    pattern <- Head :: a -> [a]
    pattern Head x <- x : _

    -- Symmetric Bidirectional DataLike Pattern
    --    optional mark "<->" here
    --       v
    pattern <-> Pair :: a -> b -> (a, b)
    pattern Pair x y = (x, y)

    -- Asymmetric Bidirectional DataLike Pattern
    --    optional mark "<-" here
    --       v
    pattern <- Double :: (Eq a) |- a -> (a, a)
    pattern Double a <- (fromUniTuple -> Just a)
      where
         --    optional mark "->" here
         --     v
        pattern -> Double :: a -> (a, a)
        Double a = (a, a)

where we use the following marks for directions in Signatures:

- ``<-`` mark for Left-Handed Signature
- ``->`` mark for Right-Handed Signature
- ``<->`` mark for Both-Handed Signature

These marks are not keywords.

Unpinning for Pattern-Synonyms Signatures
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#. Unpinning for Unidirectional and Symmetric Bidirectional Pattern Signatures is trivial.

#. Unpinning for Asymmetrical Bidirectional Pattern Signatures could be **partial**
   (just like function signatures for function declarations, 
   which consist of  ``where`` clause, are partly unpinned).
   ::

    -- unpinned LH-signature 
    pattern Double :: (Eq a) |- a -> (a, a)

    -- LH-declaration
    pattern Double a <- (fromUniTuple -> Just a)
      where
        -- pinned RH-signature
        pattern Double :: a -> (a, a)
        -- RH-declaration
        Double a = (a, a)

#. Unpinning for Asymmetrical Bidirectional Pattern Signatures could be **total**
   when both Signatures are explicitly directional.
   ::

    -- unpinned LH-signature 
    pattern <- Double :: (Eq a) |- a -> (a, a)
    -- unpinned RH-signature 
    pattern -> Double :: a -> (a, a)

    -- LH-declaration
    pattern Double a <- (fromUniTuple -> Just a)
      where
        -- RH-declaration
        Double a = (a, a)

Bi-Signatures Representation for Patterns
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#. For unification purposes, **all patterns** has required 1 Signature, 
   which is One-Left-Handed Signature.

   And Bidirectional Patterns have a Second-Right-Handed Signature.

   So, Unidirectional DataLike Pattern has 1 Signature, and it is always a Left-Handed Signature.

#. Commands in ``ghci`` - ``:type`` and ``:kind`` for patterns shows bi-signatures 
   with direction marks.

#. The compiler could describe types and kinds for patterns 
   with direction marks in Error messages.

Syntax changes for GHC
~~~~~~~~~~~~~~~~~~~~~~~~

The formal grammar changes for assigning pattern-synonym signatures:

.. code:: abnf

    pattern_synonym_sig ::= 'pattern' [ dirway ] sign1way      --; upd

    sign1way ::= patslist '::' sigtype

    dirway   ::= '<->'                                         --; new
               | '↔'
               | '<-'
               | '->'

Directional markers are not keywords and could be "overlapped" with 
operator-function or operator-type declarations.

To avoid Unicode renaming with ``UnicodeSyntax`` extension (since ``<->`` is not a keyword), 
we explicitly allow use ``↔`` (Left Right Arrow, U+2194) symbol to represent ``<->`` mark
regardless if ``UnicodeSyntax`` is switched on or off.

Syntax changes for GHCI
~~~~~~~~~~~~~~~~~~~~~~~~

#. For ``:info`` command for ``ghci`` we describe Signatures for Asymmetric Pattern in next format

   .. code:: none

    ghci> :info <PatName>
    pattern <PatName> <- :: <PatSignatureObverse> 
      where
        pattern <PatName> -> :: <PatSignatureReverse>

#. For ``:type`` and ``:kind`` command for ``ghci`` we show 2 Signatures (if it has 2) in next format

   .. code:: none

    ghci> :type <PatName>
      <PatName> <- :: <PatSignatureObverse>
    [ <PatName> -> :: <PatSignatureReverse> ]

#. For ``:type`` and ``:kind`` command for ``ghci`` we add optional parameter ``+pd <PatDirection>`` for patterns only

   .. code:: none

    ghci> :type +pd <PatDirection> <PatName>
    <PatName> <PatDirection> :: <PatSignatureDirection>

#. The compiler errors with Bi-Signatures uses same format as ``:type`` command


Examples
--------

Bi-Signatures for Bidirectional Patterns
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Several examples of Bi-Signatures for Bidirectional Patterns:
::

    pattern Zero :: (Num a, Eq a) => a
    pattern Zero <- ((== 0) -> True)
      where
        pattern Zero :: Num a => a
        Zero = 0


    pattern NF :: a -> NF a
    pattern NF a <- UnsafeNF a 
      where
        pattern NF :: NFData a => a -> NF a
        NF a = a `deepseq` UnsafeNF a

Same examples, but with Unpinned signatures and Explicit direction in Signatures
::

    pattern <- Zero :: (Num a, Eq a) => a
    pattern -> Zero :: Num a => a

    pattern <- NF :: a -> NF a
    pattern -> NF :: NFData a => a -> NF a

    --

    pattern Zero <- ((== 0) -> True)
      where
        Zero = 0

    pattern NF a <- UnsafeNF a 
      where
        NF a = a `deepseq` UnsafeNF a

Bi-Signatures for ``:type`` and ``:kind`` commands in GHCI
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

GHCI shows in a slightly different format for ``:type`` and ``:kind`` commands 
for patterns that it was used before

.. code:: none

    ghci> :t Pair
    Pair <- :: a -> b -> (a, b)
    Pair -> :: a -> b -> (a, b)

    ////

    ghci> :t Head
    Head <- :: a -> [a]

    ghci> :t +pd <- Head
    Head <- :: a -> [a]

    ghci> :t +pd -> Head
    ERROR

    ////

    ghci> :t Double
    Double <- :: (Eq a) |- a -> (a, a)
    Double -> :: a -> (a, a)

    ghci> :t +pd <- Double
    Double <- :: (Eq a) |- a -> (a, a)

    ghci> :t +pd -> Double
    Double -> :: a -> (a, a)

Effect and Interactions
-----------------------

Template Haskel
~~~~~~~~~~~~~~~~~~

Template Haskell should also need updating for more flexible signatures for data-like patterns.


Costs and Drawbacks
-------------------

We expect the implementation and maintenance costs of the separator change to be of average difficulty.


Backward Compatibility
----------------------



Alternatives
------------

The primary alternative is "status quo".

Alternative markers
~~~~~~~~~~~~~~~~~~~~~~~~

We could choose a different  markers for Bi-signatures in pattern signatures
instead of proposed ``->`` , ``<-`` and ``<->`` markers.

Why ``->`` and ``<-`` are chosen? **Pro**: they shows direction. They are already keywords.
**Cons**: both look like type application.

Use different *operators* as separators, for example:

#. Use ``=>`` and ``<-`` for separator. **Pro**: they show direction. They are already keywords.
   **Cons**: ``<-`` looks like type application and ``=>`` looks like context separator.

#. Use ``<=>`` instead of ``<->`` for marker. **Pro**: they show direction.
   **Cons**: ``<=>`` looks like context separator or equality.


Unresolved Questions
--------------------

None.


Implementation Plan
-------------------

Unclear. The author cannot implement this proposal.


Acknowledgments
---------------

- `Bodigrim <https://github.com/Bodigrim>`_, for proposing unblocking implementation bi-signature syntax in the pull discussion.


Endorsements
-------------
