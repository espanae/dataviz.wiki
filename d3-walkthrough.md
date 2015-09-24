### How D3.js visualizes the tree

Create a new tree layout with a pre-defined width and height.

`var tree = d3.layout.tree().size([height, width]);`

Run the tree layout, returning the array of nodes associated with the specified root node.

`var nodes = tree.nodes(root).reverse(),
     links = tree.links(nodes);`

### Customizing the icons

To customize icon, change the 'src' attribute of the image in the form in index.php. To remove the image, just remove or comment out the <img /> tag.``