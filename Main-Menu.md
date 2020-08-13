# The Main Menu

Eddy's **Main Menu** has the following menu items:
* File
* Edit
* View
* Ontology
* Tools
* Window
* Help

We'll go over them one by one.

## File

From the **File** menu item, you can create a new diagram or open a project, save the current project, import/export the ontology, or export the ontology diagrams.

### Import/Export Ontology

Through the **Import Ontology** option, you can import the Graphol diagrams from external ontology projects into your current project. The import procedure will create new diagrams in your project, one for each selected diagram, and add all the ontology metadata as well.

By default, when saving Graphol diagrams, Eddy adopts a proprietary XML-based file format, which we simply call `graphol`. In addition to the default format, through the **Export Ontology** option, Eddy allows to export one or more Graphol diagrams in OWL 2 formats, to support interaction with third-party tools such as OWL 2 reasoners and editors like Protégé. Currently supported OWL 2 syntaxes are: Functional-Style syntax, Manchester OWL syntax, RDF/XML syntax for OWL and Turtle syntax. The user can either choose to export the whole Graphol ontology into OWL 2, or to export only specific diagrams or only specific types of OWL 2 axioms. 

![](http://www.obdasystems.com/sites/default/files/EddyUserManual-images/owl-export.png)

From a technical standpoint, the OWL 2 serialisation of Graphol ontologies has been performed with the help of the OWL API, which allows us to ensure compatibility between the OWL 2 serialisation of Graphol ontologies produced by Eddy and the majority of OWL 2 reasoners and editors.

### Export Ontology diagrams

This option allows you to export one or more of the ontology diagrams, in one of the following file types: Graphol, PDF, PNG, JPG, and BMP.

## Edit

The **Edit** menu allows you to perform diagram editing operations such as Undo/Redo, cut/copy and paste, and also automatic composition actions on the selected ontology node (when available).

## View

The **View** menu allows you to select which components of the interface to show or to hide, among the toolbars and widgets, and also lets you choose the rendering for the elements in the ontology. The rendering options are:
* **Full IRI**
* **Prefixed IRI**
* **Simple Name**
* **Label**, in which case you can choose the preferred language between the predefined ones and, eventually, any custom ones you might have added.

## Ontology

The **Ontology** menu lets you access Eddy's [syntactic and semantic validation](https://github.com/obdasystems/eddy/wiki/Validation) features, and the [Ontology Manager](https://github.com/obdasystems/eddy/wiki/Ontology-Manager).

## Tools

The **Tools** menu gives access to the **System Log**, and allows to install new plugins.

![](http://www.obdasystems.com/sites/default/files/EddyUserManual-images/eddy-log.png)

## Window

The **Window** menu let you open/close the diagrams in the Modeling Canvas.

## Help

The **Help** menu provides a search functionality, and links to all of Graphol and Eddy's relevant websites.