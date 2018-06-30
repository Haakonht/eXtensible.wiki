Welcome to the eXtensible wiki!

eXtensible is a Java drawing tool created as a learning experience in GUI applications and XML parsing.

![](https://imgur.com/a/EAAzHbt)

It is currently able to draw images in a proprietary format (Could have used .SVG but I wanted to have a deeper understanding of XML parsing and therefore chose to create my own form of XML layers and shape descriptions)

It can handle layers, bitmaps and transparency and each file can also include multiple drawings which will be displayed in the application as it's own tabs.

Lazy instantiation and branching render paths is key to the operation of this project, without smaller optimizations along the way the render time for each image upon changes would take too long.

For 