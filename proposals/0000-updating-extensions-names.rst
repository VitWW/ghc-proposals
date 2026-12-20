Updating Extension Names
============================

.. author:: Viktor WW
.. date-accepted:: 
.. ticket-url:: 
.. implemented:: 
.. highlight:: haskell
.. header:: This proposal is `discussed at this pull request <https://github.com/ghc-proposals/ghc-proposals/pull/790>`_.
.. sectnum::
.. contents::

We propose to update Extension Names - add new, more meaningful ones,
and make the current ones synonyms.

Motivation
----------

The new 10th anniversary version of GHC becomes available.

So, it is the right time to update Extension Names!

GHC supports 136 extensions (which are described in 
`Overview of all language extensions
<https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/table.html>`__ )

6 additional extensions are already accepted, but not implemented yet:

- ``ExtraCommas``
- ``ImportShadowing``
- ``LazyFieldAnnotations``
- ``MeaningfulMainReturn``
- ``QualifiedStrings``
- ``StringInterpolation``

Some extension names are meaningful!
If someone wakes me at 3 AM and asks me what extension ``ApplicativeDo`` means,
I reply that it is allowing a ``do`` syntax for ``Applicative``, not for ``Monad``.

Some extension names are meaningless!
If someone wakes me at 3 AM and asks me what the extension ``TypeAbstractions`` means,
I reply that it is "some abstraction" over type, so maybe this is about **Kinds**.
And what about ``TransformListComp``?

Some extension names are duplicated!
What is the difference between ``DisambiguateRecordFields`` and ``DuplicateRecordFields``?

Some extension names have wrong terminology, which pollutes all the documentation!
Types are not linear in the ``LinearTypes`` extension!
There is no existential quantifier ``exists a.`` / ``∃a.`` in the ``ExistentialQuantification`` extension!
And it is not about synonyms of patterns in the ``PatternSynonyms`` extension.

Some related extension looks like unrelated!
Is ``BangPatterns`` retated to ``Strict`` or not?
And what about ``ImplicitStagePersistence`` and `ExplicitLevelImports```?

Some unrelated extension looks like related!
For example ``OverloadedRecordDot`` and ``OverloadedStrings`` and many otheres.

Most people just use mnemonics to remember all the names of extensions.
But it is too many of them now to remember well every name.

The time has come to make all names of extensions meaningful!

Even though this proposal looks controversial, it is quite minimalistic.


Proposed Change Specification
-----------------------------

We introduce new extension names and make the current ones synonyms.

Reasons why the name is changed and why a new specific name is chosen 
are described further.

The table of new and current extension names in alphabetical order:

===========================  ================================== ================
Current Extension name       New Extension name                 Reason number
===========================  ================================== ================
AllowAmbiguousTypes          AmbiguousTypes                     1
BangPatterns                 StrictPatterns                     2 (*see* 33)
DataKinds                    DataKindPromotions                 3
DefaultSignatures            DefaultedClassMethods              4
DisambiguateRecordFields     HomoTypedDuplicateFields           5
DuplicateRecordFields        HeteroTypedDuplicateFields         6 (*see* 5)
ExistentialQuantification    ExistentialForAll                  7
ExtendedDefaultRules         LiberalDefaultDecls                8
ExtendedLiterals             SuffixedLiterals                   9
ForeignFunctionInterface     FFI                                10
FunctionalDependencies       ClassFunDependencies               11
GADTSyntax                   SignaturedDataDecls                12
ImplicitParams               ConstraintLikeFunctions            13
ImplicitStagePersistence     ImplicitMixedLevelsPersistence     14
ImportShadowing              ImplicitShadowableImport           15
InstanceSigs                 InstanceMethodSignatures           16
KindSignatures               KindAnnotations                    17
LazyFieldAnnotations         ExplicitLazyDataFields             18 (*see* 33)
LinearTypes                  LinearConsumption                  19
MagicHash                    HashSuffixedNames                  20
MeaningfulMainReturn         ExitCodedMainReturn                21
NamedDefaults                SeparatedDefaultDecls              22
NamedFieldPuns               RecordFieldsPuns                   23
NumDecimals                  RealLookingIntegers                24
OverloadedRecordDot          RecordDotSelector                  25
OverloadedRecordUpdate       FieldUpdateDotSelector             26 (*see* 25)
PatternGuards                CaseGuards                         27
PatternSynonyms              DataLikePatterns                   28
PolyKinds                    ImplicitPolyKinds                  29
RebindableSyntax             ImplicitUnPreludedOverloading      30
RequiredTypeArguments        RequiredTypeParameters             31
StandaloneKindSignatures     ExplicitKindSignatures             32
Strict                       ImplicitStrictParameters           33
StrictData                   ImplicitStrictDataFields           34 (*see* 33)
TemplateHaskell              Templates                          35
TemplateHaskellQuotes        QuasiQuotedTemplates               36 (*see* 35)
TraditionalRecordSyntax      Records                            37
TransformListComp            SQLLikeListComp                    38
TypeAbstractions             ExplicitTypeParemeters             39
TypeApplications             ExplicitTypeArguments              40 (*see* 39)
TypeData                     DataLikeKindDecls                  41 (*see* 3)
TypeSynonymInstances         InstancesUseTypeSynonyms           42
===========================  ================================== ================

This is 42 new extension names. Which is about 29% of all names.

Lightweight changes in GHC
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In fresh implemented or not-yet-implemented extensions
old names are replaced with new ones without a synonym.

But what to do with stable long-supported names?

Not everyone knows, but ``GeneralizedNewtypeDeriving`` extension 
has no one, but two names:

- US-spelling with "Z" ``GeneralizedNewtypeDeriving`` since GHC 6.8.1.
- British-spelling with "S" ``GeneralisedNewtypeDeriving`` since GHC 8.6.1.

This is because the British variant is not an additional extension, but
US variant language extension has an alternate name: the British one.

Adding an alternate name means adding literally just 1 line of code in GHC.
It is change ``extensionAlternateNames`` function at ``compiler/GHC/Driver/Flags.hs``

This proposal suggests adding extension alternate names to current names.

And for GHC 10.+ versions in Stage 2, names will be swapped,
Old names will become alternate names to new names.

The only place in the documentation where old names are used - 
in the description of such an extension as a synonym.

Reasons for renaming
~~~~~~~~~~~~~~~~~~~~~~

#. *Current name:* ``AllowAmbiguousTypes``

   Most extensions 
   have a description, which starts with "Allow ...",
   so the "allow" word is redundant here.
   
   So, **the new name** ``AmbiguousTypes`` **is chosen.**

#. see (33) for ``BangPatterns``
   
#. *Current names:* ``DataKinds`` and ``TypeData``

   Both ``DataKinds`` and ``TypeData`` have unclear meanings and
   they overlap a bit with each other.
   They also look unrelated.
   
   ``DataKinds`` is about promotion ``data`` to kinds.

   So, **the new name** ``DataKindPromotions`` **is chosen.**

   ``TypeData`` is about declaring kinds the same way as ``data``.

   So, **the new name** ``DataLikeKindDecls`` **is chosen.**

#. *Current name:* ``DefaultSignatures``

   It is not about signatures of ``default``declarations.
   
   It is about the default realization of a class method, 
   with specific signatures, marked with the ``default`` keyword.

   So, **the new name** ``DefaultedClassMethods`` **is chosen.**

#. *Current names:* ``DisambiguateRecordFields`` and ``DuplicateRecordFields``

   Both ``DuplicateRecordFields`` and ``DisambiguateRecordFields`` 
   have tautological meanings, and they overlap a bit with each other.
   
   ``DuplicateRecordFields`` is about using duplicate record fields,
   which has different types.

   So, **the new name** ``HeteroTypedDuplicateFields`` **is chosen.**

   ``DisambiguateRecordFields`` is about limited use of duplicate record fields,
   which have the same types.

   So, **the new name** ``HomoTypedDuplicateFields`` **is chosen.**

#. see (5) for ``DuplicateRecordFields``

#. *Current name:* ``ExistentialQuantification``

   It is not about 
   existential quantifier ``exists a.`` / ``∃a.``.
   
   It is about universal quantifier ``forall a.`` / ``∀a.`` , 
   which is used in an existential role.

   So, **the new name** ``ExistentialForAll`` **is chosen.**

#. *Current name:* ``ExtendedDefaultRules`` 

   It has a relative name and unclear meaning. 
   Extended relative to what? And which Rules are mentioned here?
   
   The extension is about Default Declarations, 
   which has liberal limitations relative to H98 limitations.

   So, **the new name** ``LiberalDefaultDecls`` **is chosen.**

#. *Current name:* ``ExtendedLiterals`` 

   It has a relative name. 
   Extended relative to what?
   
   It is about Literals with suffixes, 
   which specify the type and a bit-size of the literals.

   So, **the new name** ``SuffixedLiterals`` **is chosen.**
   
#. *Current name:* ``ForeignFunctionInterface`` 

   It is a good name.
   But similar extensions have the abbreviation "FFI"
   in their names: ``InterruptibleFFI``, ``UnliftedFFITypes``

   So, **the new name** ``FFI`` **is chosen.**

#. *Current name:* ``FunctionalDependencies`` 

   It is a good name.
   But there already exists an extension ``TypeFamilyDependencies``,
   and we need to clarify which dependencies are meant.

   So, **the new name** ``ClassFunDependencies`` **is chosen.**

#. *Current name:* ``GADTSyntax`` 

   It is a memorable name, but it is not self-explanatored.
   It has a relative name. What syntax is for GADTs?
   
   The extension is about using type signatures for data and newtype declarations.

   So, **the new name** ``SignaturedDataDecls`` **is chosen.**

#. *Current name:* ``ImplicitParams`` 

   It has very broken terminology.
   And the extension is neither about implicit rules nor about params.
   
   It is about specially marked functions.
   Such functions could be explicitly or implicitly contexted, and they look
   like constraints.
   Being contexted, such functions are used as implicit parameters.

   But also such functions have properties of ordinary functions:
   they could be explicitly defined, shadowed and
   used as arguments.
   
   So, **the new name** ``ConstraintLikeFunctions`` **is chosen.**

#. *Current name:* ``ImplicitStagePersistence`` 

   It has very broken terminology.
   In the extension, there are levels and stages.
   There is also a persistence, which is (?)always
   cross-staged:  path-based and serialization-based.
   
   Which one is for this extension?
   
   Also, this extension looks unrelated to 
   ``ExplicitLevelImports`` extension.
   
   The extension is about path-based persistence of stage,
   which looks like mixing levels (separately positive ones and negative ones).

   So, **the new name** ``ImplicitMixedLevelsPersistence`` **is chosen.**

#. *Current name:* ``ImportShadowing`` 

   It is a partial name.
   It is about Imports and about Shadowing,
   but it is not about allowing them.
 
   It is about implicit rules, 
   which forcefully make names from imports shadowable.

   So, **the new name** ``ImplicitShadowableImport`` **is chosen.**
  
#. *Current name:* ``InstanceSigs`` 

   It is not about 
   signatures of instances.
   
   It is about allowing explicit signatures for methods inside instances.

   So, **the new name** ``InstanceMethodSignatures`` **is chosen.**

#. *Current name:* ``KindSignatures`` 

   It is not about 
   signatures of kinds.
   
   It is about allowing kind annotations for 
   some type parameters and arguments.

   So, **the new name** ``KindAnnotations`` **is chosen.**

#. see (33) for ``LazyFieldAnnotations``

#. *Current name:* ``LinearTypes`` 

   It is not about linear types.
   
   It is about linear consumption of functional parameters.

   So, **the new name** ``LinearConsumption`` **is chosen.**

#. *Current name:* ``MagicHash`` 

   It has a relative name and magical. How magical is Hash?
   
   It is about using Hash as a suffix in identifers/names.

   So, **the new name** ``HashSuffixedNames`` **is chosen.**

#. *Current name:* ``MeaningfulMainReturn`` 

   It has a relative name. How meaningful?
   
   It is about action after finishing the ``main`` function, 
   which terminates evaluation with the exit code.

   So, **the new name** ``ExitCodedMainReturn`` **is chosen.**

#. *Current name:* ``NamedDefaults`` 

   It has an unclear which default?
   
   It is about allowing separated by a classnames default declarations.

   So, **the new name** ``SeparatedDefaultDecls`` **is chosen.**

#. *Current name:* ``NamedFieldPuns`` 

   It has an outdated terminology. Which field is named?
   
   The extesion is about punning record fields.

   So, **the new name** ``RecordFieldsPuns`` **is chosen.**

#. *Current name:* ``NumDecimals`` 

   It has unclear meanings, even though it is described quite directly, about "Num" class overloading.
   
   The extension is about parsing Real-Looking literals in Scientific notation as Integers.

   So, **the new name** ``RealLookingIntegers`` **is chosen.**
   
#. *Current names:* ``OverloadedRecordDot`` and ``OverloadedRecordUpdate``

   Both ``OverloadedRecordDot`` and ``OverloadedRecordUpdate`` 
   have unclear meanings and
   they overlap a bit with each other.
   Additionally, they have nothing in common with "overloading",
   like ``OverloadedStrings``, ``OverloadedLists`` and ``OverloadedLabels``.
   
   ``OverloadedRecordDot`` is about using a tight dot as a record selector.

   So, **the new name** ``RecordDotSelector`` **is chosen.**

   ``OverloadedRecordUpdate`` is about using a tight dot 
   as a record field selector for updating.

   So, **the new name** ``FieldUpdateDotSelector`` **is chosen.**

#. see (25) for ``OverloadedRecordUpdate``

#. *Current name:* ``PatternGuards`` 

   It has an unclear name. What is the pattern in this guard?
   
   It is about allowing guards in case altenatives.

   So, **the new name** ``CaseGuards`` **is chosen.**

#. *Current name:* ``PatternSynonyms`` 

   It has very broken terminology.
   It is not about synonyms of patterns.
   
   It is about patterns, usually form data constructors, 
   which look like data constructors.

   So, **the new name** ``DataLikePatterns`` **is chosen.**

#. *Current name:* ``PolyKinds`` 

   It is a partial name.
   It is about kinds and about polymorphism,
   but it is not about polymorphic kinds.
 
   It is about implicit rules, 
   which forcefully make kinds to be polymorphic during inferring.

   So, **the new name** ``ImplicitPolyKinds`` **is chosen.**

#. *Current name:* ``RebindableSyntax`` 

   It is not about syntax. 
   And it is unclear which specific binding it means.
   
   It is about implicit rules,
   which disqualify overloading function names from Prelude.

   So, **the new name** ``ImplicitUnPreludedOverloading`` **is chosen.**
  
#. *Current name:* ``RequiredTypeArguments`` 

   It is not about arguments.  ::
   
      --  parameters
      --  | | |
      --  v v v
      foo x y z = bar z y x
      --              ^ ^ ^
      --              | | |
      --           arguments
	  
   A mnemonic says "(P)Parameters are for (P)Placeholders, 
   (A)Arguments are for (A)Actual use."
   
   Extension is about parameters,
   which could be a requested type.

   So, **the new name** ``RequiredTypeParameters`` **is chosen.**
   
   (see Alternative)

#. *Current name:* ``StandaloneKindSignatures`` 

   It has a unclear name. Does esist Non-Standalone Kind Signatures?
   
   The extesion is about explicit writing Kind Signatures.

   So, **the new name** ``ExplicitKindSignatures`` **is chosen.**

#. *Current names:* ``Strict``, ``StrictData``, ``BangPatterns`` and ``LazyFieldAnnotations``

   Both ``Strict`` and ``StrictData`` 
   have wrong meanings.
   ``Strict`` is not about allowing strict evaluation.
   But ``BangPatterns`` force it!
   And ``StrictData`` is not about data.
   
   ``BangPatterns`` is a good name, but it looks 
   unrelated to ``Strict*`` extensions.
   It marks values, which should be evaluated strictly.

   So, **the new name** ``StrictPatterns`` **is chosen.**
   
   ``Strict`` is about implicit strict function parameters.

   So, **the new name** ``ImplicitStrictParameters`` **is chosen.**

   ``StrictData`` is about implicit strict data fields.

   So, **the new name** ``ImplicitStrictDataFields`` **is chosen.**

   ``LazyFieldAnnotations`` is a good name, but it looks 
   unrelated to ``StrictData`` extensions.
   It marks data fields, which should be evaluated lazily.

   So, **the new name** ``ExplicitLazyDataFields`` **is chosen.**

#. see (33) for ``StrictData``

#. *Current names:* ``TemplateHaskell`` and ``TemplateHaskellQuotes``

   Both ``TemplateHaskell`` and ``TemplateHaskellQuotes`` 
   have good names, but outdated, and
   they overlap a bit with each other.
   
   ``TemplateHaskell`` is about allowing templates.

   So, **the new name** ``Templates`` **is chosen.**

   ``TemplateHaskellQuotes`` is about using quasi-qoutes for templates.

   So, **the new name** ``QuasiQuotedTemplates`` **is chosen.**

#. see (35) for ``TemplateHaskellQuotes``

#. *Current name:* ``TraditionalRecordSyntax`` 

   It has a unclear name. Does esist Non-Traditional Record Syntax?
   
   The extesion is about allowing Records: to define and to use.

   So, **the new name** ``Records`` **is chosen.**

#. *Current name:* ``TransformListComp`` 

   It has a relative name. 
   How are list comprehensions transformed?
   
   It is about adding a special syntax inside the list comprehensions,
   which looks like SQL syntax.

   So, **the new name** ``SQLLikeListComp`` **is chosen.**
 
#. *Current names:* ``TypeAbstractions`` and ``TypeApplications``

   Both ``TypeAbstractions`` and ``TypeApplications`` 
   have unclear meanings and
   they overlap a bit with each other.
   Additionally, it is unclear what "abstractions" means.
   
   ``TypeAbstractions`` is about explicit writing types 
   as function parameters.

   So, **the new name** ``ExplicitTypeParemeters`` **is chosen.**

   ``TypeApplications``  is about explicit writing types 
   as function arguments.

   So, **the new name** ``ExplicitTypeArguments`` **is chosen.**

#. see (39) for ``TypeApplications``

#. see (3) for ``TypeData``

#. *Current name:* ``TypeSynonymInstances`` 

   It has multiple meanings
   and it is unclear which meaning is the right one:
   either about typing synonym of instances or 
   about instances with the synonym-of-types property 
   or something else.
   
   Additionally, they have a name which is similar to
   other extensions, which have nothing in common 
   with "instance properties",
   like ``UndecidableInstances``, ``FlexibleInstances`` 
   or ``IncoherentInstances``, ``OverlappingInstances``.
   
   Extension is about using type synonyms in instances.

   So, **the new name** ``InstancesUseTypeSynonyms`` **is chosen.**
   

Examples
--------

This extension allows writing more meaningful extension names in
LANGUAGE pragma.
::

    {-# LANGUGE FFI #-}
    {-# LANGUGE ExistentialForAll      #-}
    {-# LANGUGE ExplicitTypeParemeters #-}
    {-# LANGUGE ExplicitTypeArguments  #-}
    {-# LANGUGE DataLikeKindDecls      #-}
    {-# LANGUGE RequiredTypeParameters #-}
    {-# LANGUGE RealLikeIntegers       #-}
	
    main :: IO ()
    main = pure ()

The meanings of the new language extensions are understood from the meaningful new names.


Costs and Drawbacks
-------------------

We expect the implementation and maintenance costs
has low difficulty.

Additional cost is to change the documentation.


Backward Compatibility
----------------------

No breakage, as the new syntax is only enabled with the extension.


Alternatives
------------

The primary alternative is "status quo".

Alternative names for extensions
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Some additional extension names could be renamed too.

Some extension names are good enough and should not be renamed.

Some extension names could be renamed to names other than the proposed ones.

For example:

- ``DelegatedTypeParameters`` is a better name then a ``RequiredTypeParameters``,
  but it requires changing the terminology


Unresolved Questions
--------------------

None.


Implementation Plan
-------------------

Unclear. The author cannot implement this proposal.


Acknowledgments
---------------


Endorsements
-------------
