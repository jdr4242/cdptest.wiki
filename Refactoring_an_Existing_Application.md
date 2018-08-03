# Refactoring an Existing Application

\*  
*

![](attachments/806426304/806426299.png)

------------------------------------------------------------------------

# Refactoring an Existing Application

When refactoring an existing application to microServices, you can draw
from a lot of known information, implementation, and data stores.

Be careful not to influence your domain design by using that information
too early. ***<span class="underline">If you use the existing
implementation too early, you risk just recreating what you have, with
no substantial benefits from microServices.</span>***

That said, you shouldn’t completely ignore the current implementation
either. Domain-Driven Design technique is intended to understand the
business processes, the outcomes and significant events, and then the
data, placing emphasis on the **processes** **first**.

Using the existing implementation too soon can cause a more data-centric
view that will significantly distort your domain model. Instead, use it
to:

-   prove or disprove assertions about the business processes,
-   understand requirements,
-   identify the user interactions needed with the system,
-   verify the data needed (when you get to that point), and
-   determine how you’ll map your current state to the desired end
    state.

## Refactoring Approach

![](attachments/806426304/806426300.png)  

## Refactoring

It’s tempting to use an existing application to define the processes;
you’ll need to retain these capabilities for backwards compatibility
after all. However, you should only use an existing app to identify the
processes that need retaining. You shouldn’t recreate the existing
implementation, but use it to identify the needed behaviors. In reality,
you’ll probably reuse a large amount of the implementation when you
finish the analysis, although it may be broken up and moved around a
bit.

It’s important that you DO NOT use the existing implementation to drive
the analysis because:

-   In most cases (especially as systems evolve over time), it has
    likely had new features added that aren’t in the same domain and
    might need to move.
-   Over time, business processes may have evolved and requirements may
    have changed. The legacy application may have added “workarounds” or
    “circumvention” to accommodate these, which can cause a complex and
    fragile implementation with more costs and development time. These
    evolutionary changes can also hide the true business requirements.
-   The benefits of loose coupling (like eventual consistency or
    componentization), while difficult to discover when analyzing the
    current implementation, will become evident as you identify, model,
    and understand the process.
-   You’ll have difficulty identifying the bounded contexts and the
    resulting microServices if you only consider the existing
    application. But as you model and understand the processes, events,
    and data needed to support the processes, it will get much easier.

To start identifying the set of operations it’s fine to use the existing
application as the source of operations that a client can request or
perform. However, don’t favor it other than to reference it for
questions during the analysis. You might find insights from the analysis
that the current implementation would never expose, and that it’s much
more accurate.

Even with refactoring, the analysis generally follows the same approach
as with new applications. Consider the refactoring notes above and
proceed like you’re doing a new application, but use the existing one as
your information source.

When refactoring an existing application, initially use it only to
identify the operations that a user can do. Don’t use the implementation
at this point, and definitely don’t use the data model yet. Focus on the
business processes.

See the phases in the diagram above and note that you can switch back
and forth between phases with no sequence or limit. Allow yourself this
flexibility because it is impossible to understand all aspects of one
area before discovering others.

Analyzing software systems almost always introduces new concepts while
discussing the process. SMEs may talk about the lifecycle or business
rules, interfaces or external systems, or talk about requirements while
discussing the business process. Analysts don’t think sequentially, so
you can’t make them do all of one concept, then all of another without
missing things. Instead, let the discussion and discovery drive the
modeling and analysis instead of the other way around.

This “messy” process requires good model management, using modeling
tools that provide easy refactoring, moving, renaming, and linking. The
tools should have the ability to organize model artifacts into groupings
(packages, folders, etc) and provide their reuse across boundaries.

You should accept up front that you won’t get it right the first time.
Take your best stab at providing packages, groupings, and model
organization based on what you know, then refine as the analysis
progresses. It’s both normal and okay to build model fragments to
explore ideas, only to delete them later when you find you didn’t
understand what the SMEs told you. These exercises nearly always
highlight domain areas that you don’t understand well, and should result
in a better, more accurate model.

These phases are encapsulated in the guiding principles (below).

## Guiding Principles

To accurately apply Domain-Driven Design, always keep these key
principles in mind:

-   **ALWAYS** get the right team and set up the right analysis and
    design environment
-   ALWAYS start from the business process that needs to be performed!
-   ALWAYS use the same language and terminology as the business.
-   ALWAYS identify the significant outcomes from the processes.
-   SOMETIMES further refine business processes as needed to eliminate
    ambiguity, clear up confusion, and to avoid misinterpretation
-   ALWAYS identify the data needed to support the business processes,
    BUT ONLY AFTER identifying and defining the business processes
-   ALWAYS define the bounded contexts from the processes, outcomes, and
    data that you'veidentified
-   ALWAYS use the existing implementation in combination with your
    domain model to determine the migration phases from the current
    state to the desired state.

## Attachments:

![](images/icons/bullet_blue.gif)
[CDP\_Logo1.png](attachments/806426304/806426299.png) (image/png)  
![](images/icons/bullet_blue.gif) [Refactoring
Wheel.png](attachments/806426304/806426300.png) (image/png)  
