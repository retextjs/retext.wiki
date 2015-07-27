# Using Retext

The following is a quick example, providing a simple introduction through building a word counter.

First, create a JavaScript file named `index.js`

```js
/* Load the module. In component it would be better to use github-style
 * <name>/<module> requires: "wooorm/retext": */
var Retext = require('retext');

function countWords(node) {
    var counter = 0;

    /* If the node is a word, add 1 to `counter`. */
    if (node.type === node.WORD_NODE){
        counter++;
    /* Otherwise, if the node has children, add the word count of each child
     * to counter. */
    } else if (node.length) {
        var iterator = -1,
            length = node.length;

        while (++iterator < length) {
            counter += countWords(node[iterator]);
        }
    }

    return counter;
}

/* Parse some natural language, and transform it into an object model: */
var root = new Retext().parse('Getting started with Retext.', function (err, root) {
  /* Count all words inside root: */
  console.log(countWords(root)); /* 4 */
});
```

Then, run it using Node.js with:
```bash
node index.js
```

Or through Component by opening the index.html file in a browser.

## Some observations

- The `countWord` method could easily be generalised into counting nodes of any given type:

    ```diff
    @@ -8,13 +8,13 @@
    -   function countWords(node) {
    +   function count(node, type) {
            var counter = 0;
    
    -       /* If the node is a word, add 1 to `counter`. */
    +       /* If the node is of the given type, add 1 to `counter`. */
    -       if (node.type === node.WORD_NODE){
    +       if (node.type === type){
                counter++;
    @@ -20,22 +20,22 @@
                while (++iterator < length) {
    -               counter += countWords(node[iterator]);
    +               counter += count(node[iterator], type);
                }
    @@ -28,30 +28,30 @@
        /* Count all words inside root: */
    -   console.log(countWords(root)); /* 4 */
    +   console.log(count(root, root.WORD_NODE)); /* 4 */
    ```
- But maybe more important is the fact that the `countWord` method (or the modified `count` method?) could be made into a plugin for better modularity and reusability.