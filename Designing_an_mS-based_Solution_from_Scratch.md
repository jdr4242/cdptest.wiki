# Designing an mS-based Solution from Scratch

![](attachments/806426310/806426308.png)

------------------------------------------------------------------------

# Designing a mS-based Solution from Scratch

Designing an implementation from scratch has a slightly simpler process
than refactoring an existing application; you usually won’t have the
same issues and pitfalls. However, most of the activities you need to
refactor are also needed to do a “clean-sheet” design, so they do have
some similarity.

Look at the phases of the approach in the diagram. Note that you can do
some of one, then switch to another, switch back, and so on with no set
sequence or limit to how many times you can revisit phases. You should
allow yourself that flexibility because you can’t understand all of one
area’s aspects before discovering others.

Analyzing software systems almost always introduces concepts in the
process of discussing the process. The SMEs may talk about some of the
lifecycle, or they might specify business rules, talk about interfaces
to external systems, or talk about all sorts of requirements while
discussing the business process. They don’t think sequentially, so
trying to make them do all of one part, then all of the next part,
rarely works and guarantees you’ll miss things. Let the discussion and
discovery drive the modeling and analysis, rather than the other way
around.

This “messy” process requires good model management, using modeling
tools that provide easy refactoring, moving, renaming, and linking. The
tools should have the ability to organize model artifacts into groupings
(packages, folders, etc) and provide their reuse across boundaries.  
  
You should accept up front that you won’t get it right the first time.
Take your best stab at providing packages, groupings, and model
organization based on what you know, then refine as the analysis
progress progresses. It’s both normal and okay to build model fragments
to explore ideas, only to delete them later when you find you didn’t
understand what the SMEs told you. These exercises nearly always
highlight domain areas that you don’t understand well, and should result
in a better, more accurate model.

These phases are encapsulated in the guiding principles (below).

## Clean Sheet Approach

![](attachments/806426310/806426309.png)

## Guiding Principles

To accurately apply Domain-Driven Design, always keep these key
principles in mind:

-   ALWAYS get the right team and set up the right analysis and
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

## Attachments:

![](images/icons/bullet_blue.gif) [Clean-Sheet
Wheel.png](attachments/806426310/806426309.png) (image/png)  
![](images/icons/bullet_blue.gif)
[CDP\_Logo1.png](attachments/806426310/806426308.png) (image/png)  
