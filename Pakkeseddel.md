
# Editor

The web editor allows for easy creation and alteration of templates (WYSIWYG).  

## Form types
* Line
  * **x1** x-position of starting point
  * **y1** y-position of starting point
  * **x2** x-position of ending point
  * **y2** y-position of ending point
  * **linewidth** width of line
  * **linestyle** style of line (solid, dotted, striped)
  * **linecolor** color of line
* Rectangle
  * **x** x-position of starting point
  * **y** y-position of starting point
  * **width** x-position of ending point
  * **height** y-position of ending point
  * **linewidth** width of line
  * **linestyle** style of line (solid, dotted, striped)
  * **linecolor** color of line
  * **fillstyle** style of line (solid, dotted, striped)
  * **fillcolor** color of line
* Circle

* Barcode
  * **x**
  * **y**
  * **width**
  * **height**

  Supported Subtypes: 
  * 1D
    * UPC-A / UPC-E
    * EAN-8 / EAN-13
    * Code-39 / Code-93 / Code-128
    * MSI
  * 2D
    * QR
    * Aztec
    * Datamatrix
    * PDF-417
# Data types

Pakkeseddel supports the following data types for input parameters:
* String
* Number
* Flag (boolean)
* Object (Groups of named attributes with above data types)
* List (List of objects)

# Printing

The printing process can be initiated by:
* an HTTP-Request POST
* an MQTT-Subscription (Planned)
* an OPC-UA-Subscription (Planned)

The following should be supported:
* Printing from a standard printer
* Printing from a parametrized printer
* Definition of a custom print job with parameters

