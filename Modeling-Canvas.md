# The Modeling Canvas

The Modeling Canvas is placed at the center of the interface, and manages the ontology diagrams through tabs. By clicking on one of the tabs you open the respective diagram. Once you have opened the diagram, you can start editing it.

## Adding a resource to the ontology: the IRI Builder

If you wish to add a new resource to the ontology, you can select a Class, Object Property, Data Property, Datatype, Individual or Literal node from the **Palette**, and drag it into the currently selected diagram. 

This operation will trigger the opening of the **IRI Builder**, through which you can define the new IRI, and add it to the ontology. Like any resource, the IRI of the element is defined by a combination of a **prefix** (which is assigned to a namespace) and the **simple name** of the element. The former is chosen from a drop-down **Prefix** list, the latter is written into the **Input** text area.

## Drawing Functionalities

Eddy offers a wide variety of drawing functionalities, from standard basic diagram editing features to more advanced features that are specifically tailored for Graphol.

Some of the more commonly-used diagram editing features are:
* bending edges or moving edge anchor points 
* resizing nodes
* moving or editing labels (by holding down the `Shift` button and dragging the label to the desired position)
* cutting/copying, pasting or dragging portions of diagrams

## Contextual Menus

Each node in the diagram has a contextual menu which you can access by right-clicking on the node. From here, you can select some Graphol-specific drawing features to help you to rapidly perform commonly recurring tasks.



For instance, as shown in Figure 3, it is possible
to choose the automatic composition of the domain or
range of a role (resp., attribute), which results in a new
blank or solid node labeled ‘exists’ being added in the
diagram, linked to the selected role node through an
appropriate dashed edge. Eddy also allows to switch
the direction of the role, by automatically inverting the
domain and range restriction nodes.
Moreover, it is possible to easily switch the label of
a hexagon or a box from the contextual menu, which
allows to instantly change the kind of operator represented by that node. This operation is syntactically
controlled in real-time by the system: Eddy is provided
with a context-aware mechanism that prevents the user
from selecting an operator node type that would result
in the composition of an invalid GRAPHOL expression
(e.g., an intersection node whose inputs are concept