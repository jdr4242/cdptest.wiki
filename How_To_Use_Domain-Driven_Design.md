# How To Use Domain-Driven Design

![](attachments/806426316/806426224.png)

------------------------------------------------------------------------

This guide describes how to solve real-world problems with Domain-Driven
Design (DDD) and UML (Unified Modeling Language).

You should already have a high-level understanding of DDD.

This guide assumes that you are familiar with the concepts of DDD and
UML, and are looking for a guide as to how to apply those concepts.

Typically, because of the microServices governance process used here at
AT&T, there is a need to rapidly discover the bounded contexts in order
to complete the approval and funding processes. After that, full design
can commence. This is the approach taken by this guide, and focuses
primarily on how to quickly identify the bounded contexts and to start
the development of the domain model to meet those goals. This guide
assumes that once the bounded contexts are understood, detailed design
of each context would then commence using the same model, refining it
with the detail. This guide does NOT discuss the detail design phases,
but leaves that up to the users.

Domain-Driven Design (DDD) is an analysis technique for designing a
business application system focused on **business operations and
outcomes** and end-user interaction with it. Contrary to many bottom-up
techniques like ERA, data discovery comes from defining the bounded
contexts and is not the major focus.

DDD’s key deliverables include the domain model and the ubiquitous
language. The domain model includes the:

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>• definition of the bounded contexts<br />
• processes<br />
• events</p></td>
<td><p>• entities<br />
• aggregates<br />
• invariants</p></td>
</tr>
</tbody>
</table>

### Please Note! DDD is <span class="underline">NOT</span> a formula, recipe, or "checklist"!

It’s an iterative process that doesn’t follow a sequence of steps or a
checklist and will differ slightly from one analysis to another. It is a
technique for doing design and will need to be adapted to each
situation. DDD practitioners should know UML enough to document the
results. They should also:

-   know the technologies used to construct applications and how they do
    it
-   have good analytical skills

-   identify and adapt their approach to different situations

One of DDD’s major goals – define a clear, precise, unambiguous, usable
domain model – is nearly always documented with the UML modeling
language. You’ll see a lot about UML in this guide, as it applies not
just in DDD, but in any Object-Oriented software design effort. If you
don’t know UML, we have special supplementary materials to help you use
it to document your domain models.

### The Approach

Approach DDD by identifying the business processes and their outcome,
the state of the system that the processes manipulate, and the different
contexts used during the processes. In other words:

-   Define the business processes (use Use Case, Activity, and/or State
    Machine diagrams)
-   Define the processes’ outcomes (use Class and Component diagrams)
-   Define the data needed to support the processes (use Class diagrams)
-   Identify the bounded contexts where all of the data items and
    processes relate to the same business activities (use Component
    diagrams)
-   Refine your analysis as you go
-   Use packages in the model to group things together as you identify
    the groupings
-   Refactor the model to improve it, and correct it as the analysis
    proceeds
-   Iterate over all of these bullet points as many times as needed

### <span class="underline">***Warning***</span>

People sometimes get stuck in “analysis paralysis” if they’re not
careful. If you lose sight of your goals, you risk using a lot of time
for little benefit. Therefore, you must remember your goals, what you
want to accomplish, and how the design should proceed. Remember, DDD’s
purpose is to identify the bounded contexts and what will be part of
each microService. At this point, you do NOT need to (or should not)
complete the entire microService design. That can be further refined
after the initial bounded contexts are discovered (see note above).

### Goals

Try not to do a complete design here; we don’t need to know the
implementation details or low-level classes or methods. You should just
identify each process’s major domain context groupings, the data, and
the outcomes. We rarely need to understand the persistent data
attributes; just the entities you need and how they relate, as part of
the identification of the contexts. We also don’t need to understand
specific algorithms or implementation details. Sometimes capturing state
machine diagrams helps to improve analysis understanding, but it’s
unusual.Detailed design later will add these and refine the model.

-   Define enough of each business process to identify the major
    activities you need to perform
-   Define the actor(s) that can request each process
-   Define the outcomes from each process
-   Define the data needed to support the process
-   Define the bounded contexts that will becomemicroServices
-   Organize the processes, outcomes, and data into these bounded
    contexts

  

A single team should perform the DDD analysis, which should result in

-   the identification the identification of the bounded contexts,
-   a high-level understanding of the business processes,
-   the process outcomes (which will become events), and
-   the high-level definition of the business state

Once analysis completes, separate teams can perform further design in
parallel on each microService (bounded context). Benefits of this
include establishing a framework to bind further design and keep them on
target, as well as more resources accelerating the design.

Even moderately complex systems can complete the first DDD analysis
stage fairly quickly, depending on the resources’ skills and
availability.

To achieve the desired outcomes and deliverables, you canapply the
general guidelines and techniques (more on these later).

## Design Artifacts

The usual design artifacts from DDD include:

**Use Cases** - An analytical tool for understanding between business
domain experts and software experts that describes the processes in
terms of business, without showing sequence or logic.

**Activity Diagrams** - Used to detail process implementations or
algorithms, these can describe any process, including complex parallel,
event-driven, or poorly-understood processes. While mostly created
during detail design, activity diagrams can be useful during DDD
analysis.

**State Machine Diagrams** - Used to diagram lifecycles by showing how
an object transitions through various states and the events/conditions
that cause it. Often developed during detail design, these can nail down
lifecycles for interesting business entities, and can help clear up
confusion. They are sometimes useful to ground the analysis and
establish a common understanding and can be used during the definition
of the bounded contexts.

**Sequence Diagrams** - Rarely used in identification of the bounded
contexts, but frequently used in detailed design, these are useful for
diagramming high-level component interaction.

**Component Diagrams** - Often used to define specific microServices and
the interfaces they expose, these can also diagram specific assembly and
dependencies between microServices, as well as event interaction
(production and consumption).

This DOES NOT mean that other UML diagrams are never created during DDD
analysis, nor does it mean that every one of these is always produced.
It depends on what you need to document. The actual artifacts will vary
from one project to another. However, the set below is usual.

![](attachments/806426316/806426225.png)

### Guidelines to Using the Process

How we get to the domain model and the ubiquitous language will vary a
little between refactoring an existing application or designing a new
one from scratch. Based on these cases, you can follow one of these
paths

-   [Refactoring an Existing
    Application](Refactoring_an_Existing_Application)
-   [Designing a mS-Based Solution From
    Scratch](Designing_an_mS-based_Solution_from_Scratch)

  

## Attachments:

![](images/icons/bullet_blue.gif)
[CDP\_Logo1.png](attachments/806426316/806426224.png) (image/png)  
![](images/icons/bullet_blue.gif) [DDD Design
Artifacts.png](attachments/806426316/806426225.png) (image/png)  
