## What does the tree parser do?
The tree parser takes a marked-up text (e.g., HTML, Gutenblocks, Markdown) and transforms it into a tree-like structure of nodes. 

<details>
<summary>Example</summary>
Input:

```html
<header>
  <h1><b>Awesome</b> Content!</h1>
</header>
<section>
  <p>You can parse this <a href='#content'>content</a> with the parser!</p>
  <img src='./image.png' alt=''/>
</section>
```

Output:

```js
StructuredNode {
  type: "StructuredNode",
  sourceStartIndex: 0,
  sourceEndIndex: 172,
  tag: "root",
  children: [
    StructuredNode {
      type: "StructuredNode",
      sourceStartIndex: 0,
      sourceEndIndex: 49,
      tag: "header",
      children: [
        Heading {
          type: "Heading",
          sourceStartIndex: 8,
          sourceEndIndex: 40,
          textContainer: {
            text: "Awesome Content!",
            formatting: [
              FormattingElement {
                type: "b",
                attributes: null,
                sourceStartIndex: 12,
                sourceEndIndex: 26,
                textStartIndex: 0,
                textEndIndex: 7
              }
            ]
          },
          level: 1
        }
      ]
    },
    StructuredNode {
      type: "StructuredNode",
      sourceStartIndex: 49,
      sourceEndIndex: 172,
      tag: "section",
      children: [
        Paragraph {
          type: "Paragraph",
          sourceStartIndex: 58,
          sourceEndIndex: 131,
          textContainer: {
            text: "You can parse this content with the parser!",
            formatting: [
              FormattingElement {
                type: "a",
                attributes: {
                  href: "#content"
                },
                sourceStartIndex: 80,
                sourceEndIndex: 110,
                textStartIndex: 19,
                textEndIndex: 26
              }
            ]
          },
          tag: "p"
        },
        Paragraph {
          type: "Paragraph",
          sourceStartIndex: 131,
          sourceEndIndex: 162,
          textContainer: {
            text: "",
            formatting: [
              FormattingElement {
                type: "img",
                attributes: {
                  src: "./image.png",
                  alt: ""
                },
                sourceStartIndex: 131,
                sourceEndIndex: 162,
                textStartIndex: -31,
                textEndIndex: -31
              }
            ]
          },
          tag: ""
        }
      ]
    }
  ]
}
```
</details>

## Elements of the parser structure
The parser structure consists of **Node elements** and a very special **TextContainer**. The `TextContainer` contains plain text together with its markup and it is meant to be used by Node elements. The Node elements are all functional blocks of the input text, such as paragraphs, headings, lists, list items, etc. Node elements that serve input to the analysis within YoastSEO.js (e.g., `Paragraph`) necessarily include at least one `TextContainer` within their internal structure. The rest of the node elements (irrelevant for YoastSEO.js analysis) contain no TextContainer (e.g., `Whitespace`).

### TextContainer
The Text element represents a piece of text that can be read by a reader. It contains a plain `text` attribute, which is used for our analysis, and an array of `formatting` elements, that represent phrasing content. Formatting elements contain the `tag` name, `startIndex` and `startIndex` of the formatting element and any attributes that belong to the formatting element. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2018).

<details>
<summary>Example of a TextContainer</summary>

```HTML
This <strong>sentence</strong> needs to be read to have value as a sentence.
```

```js
TextContainer {
  text: "This sentence needs to be read to have value as a sentence.",
  formatting: [
    FormattingElement {
      type: "strong",
      attributes: null,
      sourceStartIndex: 5,
      sourceEndIndex: 30,
      textStartIndex: 5,
      textEndIndex: 13
    }
  ]
}
```

</details>


### Node
A meta-element that encompasses all structural (=node) elements besides TextContainer. It has `type`, `startIndex` and `endIndex` attributes, which these structural elements inherit. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2051).

### Paragraph
A node that represents a paragraph of text, will be used for analysis in some assessments. The Paragraph has a `textContainer` with plain text and a markup. It also has a `tag` attribute. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2017).

<details>
<summary>Example of a Paragraph</summary>

```html
<p>This is a paragraph.</p>
```

```js
Paragraph {
  type: "Paragraph",
  sourceStartIndex: 0,
  sourceEndIndex: 27,
  textContainer: TextContainer {
    text: "This is a paragraph.",
    formatting: []
  },
  tag: "p"
}					
```

</details>


### Heading
A node that represents a heading in the text, will be used for analysis in some assessments. The Heading has a `textContainer` with plain text and a markup, as well as a `level` attribute. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2020).

<details>
<summary>Example of a Heading</summary>

```html
<h2>This is a heading.</h2>
```

```js
Heading {
  type: "Heading",
  sourceStartIndex: 0,
  sourceEndIndex: 27,
  textContainer: TextContainer {
    "text": "This is a heading.",
    "formatting": []
  },
  level: 2
}					
```

</details>


### StructuredNode
A node that represents a piece of structure that is present in the original text, but is not relevant for the further analysis of the text per se. Talking about HTML, this would encompass things like `<div>`, `<section>`, `<aside>`, `<fieldset>` and other HTML block elements. StructuredNode should have `children`, which is an array of any Nodes including StructuredNode itself, and a `tag`. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2024).

<details>
<summary>Example of a StructuredNode</summary>

```html
<div>
	<p>This is a paragraph.</p>
</div>
```

```js
StructuredNode {
  type: "StructuredNode",
  sourceStartIndex: 0,
  sourceEndIndex: 37,
  tag: "div",
  children: [
    Paragraph {
      type: "Paragraph",
      sourceStartIndex: 5,
      sourceEndIndex: 31,
      textContainer: {
        text: "This is a paragraph",
        formatting: []
      },
      tag: "p"
    }
  ]
}			
```

</details>

### ListItem 
A node that represents an item inside the `List` (see below). `ListItem`s are detected in the text based on HTML tags `<li>` or as multiple `*` signs separated by newlines. A `ListItem` should have `children`, which (just like for `StructuredNode`) can be any Node element (`Paragraph`, `Heading`, `List`, `StructuredNode`), but `ListItem` itself can only be a child of a `List`. If a `ListItem` has just a simple string of text, we make a `Paragraph` around the text (for consistency). Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2021).

<details>
<summary>Example of a ListItem</summary>

```html
<li>Coffee</li>
```

```js
ListItem {
  type: "ListItem",
  sourceStartIndex: 0,
  sourceEndIndex: 15,
  children: [
    Paragraph {
      type: "Paragraph",
      sourceStartIndex: 4,
      sourceEndIndex: 10,
      textContainer: {
        text: "Coffee",
        formatting: []
      },
      tag: ""
    }
  ]
}
```
</details>

### List
A node that represents something that is structured as a list in the text. This can be from the HTML counterparts, `<ul>` and `<ol>`. A `List` can also be created if we find consecutive `<li>` elements or if we find multiple `*` signs separated by newlines. Just like `StructuredNode`, `List` should have `children`, but it can only take one type of children - `ListItem`s. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2022).

<details>
<summary>Example of a List</summary>

```html
<ul>
  <li>Coffee</li>
  <li>Tea</li>
</ul>
```

```js
List {
  type: "List",
  sourceStartIndex: 0,
  sourceEndIndex: 36,
  ordered: false,
  children: [
    ListItem {
      type: "ListItem",
      sourceStartIndex: 4,
      sourceEndIndex: 19,
      children: [
        Paragraph {
          type: "Paragraph",
          sourceStartIndex: 8,
          sourceEndIndex: 14,
          textContainer: {
            text: "Coffee",
            formatting: []
          },
          tag: ""
        }
      ]
    },
    ListItem {
      type: "ListItem",
      sourceStartIndex: 19,
      sourceEndIndex: 31,
      children: [
        Paragraph {
          type: "Paragraph",
          sourceStartIndex: 23,
          sourceEndIndex: 26,
          textContainer: {
            text: "Tea",
            formatting: []
          },
          tag: ""
        }
      ]
    }
  ]
}
```
</details>


### StructuredIrrelevant
A node that represents a piece of structured data from the text that is not relevant for the analysis of the text. Example from HTML for this includes `<script>`, `<style>` and `<pre>`. Besides all the `Node`-specific attributes, `StructuredIrrelevant` also has a `tag` attribute and a `content` attribute, which is simply a copy of all the text within its block. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2025).

<details>
<summary>Example of a StructuredIrrelevant</summary>

```html
<script>console.log( 'This is ignored.' );</script>
```

```js
Ignored {
  type: "Ignored",
  sourceStartIndex: 0,
  sourceEndIndex: 51,
  tag: "script",
  content: "console.log( 'This is ignored.' );"
}				
```

</details>

### Whitespace
The Node that represents a bit of whitespace and has no impact on the text analysis. It is still unclear if this node is needed, though, given that we save `startIndex` and `endIndex` for every node. Similarly to `StructuredIrrelevant`, `Whitespace` has a `content` attribute. Developed [here](https://github.com/Yoast/YoastSEO.js/issues/2027).

<details>
<summary>Example of a Whitespace</summary>

```html
\t
```

```js
Whitespace {
	type: "whitespace",
	startIndex: 0,
	endIndex: 2,
	content: "\t",
} )					
```

</details>
