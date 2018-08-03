# DDD - Identify the Bounded Contexts

![](attachments/806426088/818513527.png)

------------------------------------------------------------------------

# Identify the Bounded Contexts

As you identify and capture the business processes that you need, along
with their outcomes and supporting data, natural groupings often appear,
as the related data and processes tend to clump together.

Sometimes you’ll have to break apart the data and make separate entities
for different groupings. For example, a Customer entity in one grouping
may need the ID, name, and preferences; while in another grouping they
need the ID, address, and shipper information. In this case, we’d break
the Customer into two entities, one in each grouping, and correlate them
with the same ID. (See the section on managing persistent data for more
details.) Make sure you understand this, as you may need it when
deciding on the exact boundaries. You have to look at the processes,
outcomes, AND data to decide what goes into a bounded context. Remember
that the bounded context — a single boundary where each entity serves
only one purpose – is used consistently throughout the context.

While you try to move things around, you may have to refactor the model.
This sometimes happens because you might not have much knowledge or
clear understanding as you progress through the analysis and capture
process. That will improve as the analysis improves, but you might have
to move things around more, as well as break up some artifacts and group
others.

Remember the DDD and microServices goals at all times. We want to end up
with contexts as isolated and independent as possible. Challenge your
groupings by walking through the processes and determine if they work.
If not, refactor, fix the problems, and do it again until it’s “right.”
Also, realize that you probably have an infinite number of combinations,
likely with no single “correct” answer, so you should stop when the
groupings work satisfactorily.

## Component Diagrams

The Component diagram often depicts the different microServices (or
other desired components). Used to show the provided interfaces
(interfaces published and implemented by the component), they can also
show the required interfaces (published/implemented by other components)
that this component depends on. They can also show a simple inventory,
or show interaction and dependence. It can accommodate both uses, even
divided up to show only specific aspects.

### The Component Diagram as an Inventory

You can use a Component diagram to show an inventory and organizational
view of a software system’s components (mS). In this case, it shows each
component and its interfaces. You can use boundaries to organize
components for specific purposes, such as calling out which ones are
external, proxies or facades, future, and more.



![](attachments/806426088/818513528.png)

### Component Diagram Interactions

The Component diagram can also diagram event generation (source) and
consumption (sink), and how different microServices consume events. You
can use this to document the eventual consistency within the domain.

Additionally, the Component model can diagram direct interaction between
components.



![](attachments/806426088/818513529.png)



![](attachments/806426088/818513530.png)

## Attachments:

![](images/icons/bullet_blue.gif)
[CDP\_Logo1.png](attachments/806426088/818513527.png) (image/png)  
![](images/icons/bullet_blue.gif)
[MicroServices.png](attachments/806426088/818513528.png) (image/png)  
![](images/icons/bullet_blue.gif) [Component Event
Interaction.png](attachments/806426088/818513529.png) (image/png)  
![](images/icons/bullet_blue.gif) [Component
Direct Interaction.png](attachments/806426088/818513530.png)
(image/png)  
