# HTML Assignment

### Q1. What is HTML?


HTML stands for HyperText Markup Language. It is used to create the content of the website.
---

### Q2. What is the difference between HTML Tags, elements, and attributes?

Tags

Tags defined the structure and content of a webpage. it consist of an opening tag and a closing tag

```html
<p></p>
<!-- This is a tag -->
```
Elements

HTMLelements are the buliding blocks of an HTML document. They define the structure and content of a web page

```html
 <h1>Heading1</h1>
 <!-- Tags and the content together known as elements -->

```

Attributes 

HTML atrributes provide additional information about HTML elements they are always specified in the start tag and ushally come in name/value pasris like name="value" 

```html
 <img src="" alt="">
 <!-- The src atrribute specifies the path to the image displayed.the alt attribute provide an alternate text for an image if the image canot be displayed -->


```
### Q3. What are the diffent type of list in HTML?

1:Unorderd list

Display the iterm with out a specific order

Iterms are usally marked with bullets

2:Orderd list
 
 Display iterms in specified sequence
 
 Iterms are numberd like 1,2,3,
 
 ```html
 
        <ul>
            <li>Apple</li>
            <li>Orange</li>
        </ul>
        <ol>
            <li>Apple</li>
            <li>Orange</li>
        </ol>
```
Output

![image](/assi%20example%201.png)

### Q4. What are the diffrence between "id attribute" and the" class attribute" of HTML element 
Id attribue:The id attribute is a unique identifier that is used to specify the document the id attributes in HTML are used for element identification and styling

here is an example
```html
<!DOCTYPE html>
<html>
<head>
<style>
#myHeader {
  background-color: lightblue;
  color: orange;
  padding: 40px;
  text-align: center;
} 
</style>
</head>
<body>

<h2>The id Attribute</h2>
<p>Use CSS to style an element with the id "myHeader":</p>

<h1 id="myHeader">My Header</h1>

</body>
</html
```
output

![image](./assigh%20o2.png)

calss attribute: The class atrribute  specifies one or more classnames for an element. the class attributes is mostly used to point to class in a style

here is an example
```html
<!DOCTYPE html>
<html>
<head>
<style>
h1.intro {
  color: blue;
}

p.important {
  color: green;
}
</style>
</head>
<body>

<h1 class="intro">Header 1</h1>
<p>A paragraph.</p>
<p class="important">Note that this is an important paragraph. :)</p>

</body>
</html>
```
Out put

![image](./aassi03.png)
 
 ### Q5.List varrious type of formating tags in HTML  with example

 Formating tags:formating tag in HTML is used to change the appearence of text on web page

 List of formating tags 

 . <`b`> :make some text bold

.<`s`>:make some text strong


.<`i`>:make some text in italic

.<`em`>:The tag is used define emphaized text

.<`mark`>:The mark tag define text that shoul be marked or highlighted

.<`small`>:The tag is  defined smaller text

.<`del`>:The tag is defined deleted text

.<`ins`>:The tag is defined a text that has been inserted into a document

.<`sub`>: The tag is defines subscript

.<`sup`>: The tag defines superscript text. Superscript text appears half a character above the normal line
```html
example of subscript
<p>The text contains <sub> subsctipt</sub>
text</p>
example for sperscript
<p>text contains <sup>supscript</sup>text</p>



```
Output ilke this

![image](./aasi04.png)

![image](./assg06.png)

### Q6.Explain the usage of <!DOCTYPE> yn HTML.

### defination and usage
All HTML documents must start with a <!DOCTYPE> declaration.

The declaration is not an HTML tag. It is an "information" to the browser about what document type to expect.

In HTML 5, the declaration is simple:

The latest version is HTML5:   HTML5 refers to a set of modern web technologies that comprise the latest standard of the Hypertext Markup Language
###  Usages 

Enable standards mode
 
 prevents quriks mose

 Aids in validation

 ### Q7. What is the significance of <`head `>and<`body`> tag?

 ##<``head`>:t The <`head`> element is a container for a metadata and is placed between the <`html`> tag and the <`body`> tag.

 metadata is about the HTML document. metadata is not displyed. metadata tyipically define define the document tittle, character set, style,scripts and other meta information.

 The following elements can go inside <`head`> tag
 -

- <`tittle`>it is required in every HTML document
- <`style`>

- <`base`>

- <`link`>

- <`meta`>
- <`script`

- <`noscript`>

<`body`>;The body tag contains all visible content of web page

```html
<body>
  <h1>Hello World</h1>
  <p>This is my web page.</p>
</body>
```
out put 

Hello World (big heading)

This is my web page. (paragraph)

here is an picture of <`head `> tag and <`body`>tag

![image](./ass07.png)

### Q.8 State the diffrence between inline and block elements

### Block level elemts
-------------------

A blocl level elments  always start on a new line, and the browsers automatically add some space  before and after the element. a block level element always take up the full width avilable

two commonly used block elements are:<`p`> and <`div1`>
A visited link is underlined and purple
<html>
<body>

<p style="border: 1px solid black">Hello World</p>
<div style="border: 1px solid black">Hello World</div>

<p>The P and the DIV elements are both block elements, and they will always start on a new line and take up the full width available (stretches out to the left and right as far as it can).</p>

</body>
</html>
```
out put 

![image](./asa08.png)

###  Inline elements

An inline element does not start a new line 

An inline element only takes up as much width as necessary.

```html
<p>This is <strong>important</strong> information.</p>
 Explanation:

The <strong> tag is an inline element

It is used to show strong importance

By default, text inside <strong> appears bold


```
output

![image](./aas09.png)


### Q9. What is the diffrence between <`link`> and<`a`> tag?


<`link`>:The link tag defines the realationship  between the current document and external resource.<`link`> tag is most often used to link to external style sheets or add a favcion to your web site. the <`link`> elements is empty element, it contains attributes only.

here is an example for <`link`> tag 

```html
<head>
    <link rel="stylesheet" href="styles.css">
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>


```

<`a`> tag: the a defines hyperlink, wich is used link from one page to another.the most importent attribute of the <`a`>elemnt is the herf attribute,wich indicates the link'and destination.
 
 - An unvisited link is underlined and blue
 - A visited link is underlined and purple
 
 here is an example for <`a`> tag 

 ```htm
 <a href="https://www.w3schools.com">Visit W3Scho
ols.com!</a>

 ```

 output

 ![image](./aass10.png)

 
### Q10.What is the difference between the figure and figcaption tag

The <`figure`>contained content, like illustrations, diagrams, photos, code listings, etc.

While the content of the <`figure`>s related to the main flow, its position is independent of the main flow, and if removed it should not affect the flow of the document.

The <`figcation`> tag is used add a caption for the figure

here is an exaple

```html
<!DOCTYPE html>
<html>
<body>

<h1>The figure and figcaption element</h1>

<figure>
  <img src="https://images.unsplash.com/photo-1766882077556-48b74fad74b6?q=80&w=764&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" alt="image" style="width:50%">
  <figcaption>Fig.1 - car 13.</figcaption>
</figure>

</body>
</html>
```








output

![image](./ass11.png)

### Q11. what is the difference between the HTML vs HTML5.

## HTML


HTML is the standard markup language used to create and structure web pages. It uses tags to define elements such as headings, paragraphs, images, links, and tables, which are displayed in a web browser

## HTML5
HTML5 is a markup language used to structure and present content on the web. It introduces new elements, attributes, and APIs that support multimedia, graphics, and interactive web applications without the need for external plugins.html 5 is the latest version we use

![image](./ass12.png)

### Q12. What is forms in HTML?

## forms

an html form is used to collect user input. the user input is most often sent to a server of processing.

here are some exammple

![image](./ass13.png)

```html
<!DOCTYPE html>
<html>
<body>

<h2>Text input fields</h2>

<form>
  <label for="email">email:</label><br>
  <input type="text" id="fname" name="fname" value="Jprince@"><br>
  <label for="lname">first name:</label><br>
  <input type="text" id="lname" name="lname" value="Doe">
</form>

<p>Note that the form itself is not visible.</p>

<p>Also note that the default width of text input fields is 20 characters.</p>

</body>
</html>

```
output

![image](./ass14.png)

### Q 13 Explain the types of inputs in HTML with example

#### defination:The <`input`> tag specifies an input field where the user can enter data.

here is some inputs tags

![image](./aas14.png)

```html
<!DOCTYPE html>
<html>
<body>

<h1>The input element</h1>

<form action="/action_page.php">
  <label for="fname">First name:</label>
  <input type="text" id="fname" name="fname"><br><br>
  <label for="lname">Last name:</label>
  <input type="text" id="lname" name="lname"><br><br>
  <input type="submit" value="Submit">
</form>

<p>Click the "Submit" button and the form-data will be sent to a page on the 
server called "action_page.php".</p>

</body>
</html>
```
output

![image](./ass15.png)

### Q.14 Explain the importance of meta tag and their type.

### meta tag:The <`meta`> tag defines metadata about an HTML document. Metadata is data (information) about data.<`meta`> tags always go inside the <head> element, and are typically used to specify character set, page description, keywords, author of the document, and viewport settings.

## Types of meta tag
 
 - charset meta tag: Defines the character encoding of the webpage
 
 ```html
 <meta charset="UTF-8">

 ```
 Helps display languages like English, Malayalam, etc., correctly

 - Description meta tag:Provides a short description of the webpage

 ```html
 <meta name="description" content="This is a sample website">

 ```
 it help show the search engine results

 - Key words meta tag :Specifies keywords related to the page
 
 ```html
 <meta name="keywords" content="HTML, CSS, Meta Tags">

 ```
 - Viwe port meta tag: Controls responsive design

 ```html
 <meta name="viewport" content="width=device-width, initial-scale=1.0">

 ```
 it help to make web page mobile friendly

 - Author mata tag: it speciefies author of web page

 ```html
 <meta name="author" content="Your Name">

 ```
 - refresh meta tag: it automatically refresh or redirects the web page
 ```html
 <meta http-equiv="refresh" content="5">

 ```
 - HTTP-Eqiv mata tag: Works like an HTTP header
 ```html
 <meta http-equiv="content-type" content="text/html; charset=UTF-8">

 ```
 it help to provides instructions to the browser

 - Robots meta tag: Tell search engines whether to index or follow the page
 ```html
 <meta name="robots" content="index, follow">

 ```
 ### .15 What are the sematic elements.
  #### definition
  sematic elements in html are tags that have clear meaning abou the content inside them.they help the devalopers browser and search engine

  non sematic elements: <`div`> and <`span`>

  sematic elements: <`image`>,<`table`>and <`article`>

![image](./16.png)

### Q.16 What is the diffrence between <`meter`>tag and <`progress`>tag?

progress tag:: This tag is used to represent a progress bar on the webpage in order to show the progress of a task. Some uses of the progress bar include showing the file upload/download progress on a website. The progress bar is created using the following syntax.

Syntax:

<`progress`>....<`/progress`>
Attributes: This tag accepts two attributes as mentioned below.

- max: It represents the total work is to be done for completing a task.

- value: It represents the amount of work that is already completed.
 
Example: The progress tag can also be styled using CSS. Let us look at all these attributes and progress bar styling with an exampl

here is an example

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <title>Progress tag</title>
    </head>
    <body>
        <p>Normal Progress bar</p>
        <progress></progress>
        <p>Progress bar with max and value attributes</p>
        <progress value="50" max="200"></progress>
        <p>Progress bar with CSS</p>
        <progress style="width:200px; height:40px;" ></progress>
    </body>
</html>


```
output
<!DOCTYPE html>
<html lang="en">
    <head>
        <title>Progress tag</title>
    </head>
    <body>
        <p>Normal Progress bar</p>
        <progress></progress>
        <p>Progress bar with max and value attributes</p>
        <progress value="50" max="200"></progress>
        <p>Progress bar with CSS</p>
        <progress style="width:200px; height:40px;" ></progress>
    </body>
</html>

meter tag:  A Meter tag is also known as a gauge and basically defines a scale for the measurement of data within a specified range. The uses of a meter tag may include the fuel left in the tank, the temperature of an object, etc. The meter tag is written as follows.

Syntax:

<`meter`>....</`meter`>
Attributes: This tag accepts many attributes which are listed below.

form: It defines one or more forms that the meter tag belongs to.
max: It is used to specify the maximum value of a range.
min: It is used to specify the minimum value of a range.
high: It is used to specify the range considered to be a high value.
low: It is used to specify the range value that is considered to below.
optimum: It is used to specify the optimum value for the range.
value: It is used to specify the required or actual value of the range



```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <title>Meter tag</title>
    </head>
    <body>
        <p>Normal Meter</p>
        <meter value="0.6"></meter>
        <p>Meter tag with attributes</p>
        <meter value="50" max="200" min="20"></meter>
        <p>Meter tag with CSS</p>
        <meter value="0.4" style="width:200px; height:40px;"></meter>
    </body>
</html>
```
![image](./hi.png)

 ### Q.17What is difference between the SVG and canvas HTML5 element?

 SVG stands for scalable vector grphics  The HTML <`svg`> element is a container for SVG graphics.

SVG has several methods for drawing paths, rectangles, circles, polygons, text, and much more.

## what  is SVG?

- SVG is used to define vector-based graphics for the Web

- SVG defines graphics in XML format

- Each element and attribute in SVG files can be animated

- SVG is a W3C recommendation

- SVG integrates with other standards, such as CSS, DOM, XSL and JavaScript

here is an eaxample


That means Markdown will **display it as code**, not render it.

### If you want the SVG to RENDER
➡️ **Remove the backticks entirely**

```html
<svg width="100" height="100">
  <circle cx="50" cy="50" r="40"
          stroke="green" stroke-width="4" fill="yellow" />
</svg>
```

 ouput
 
 ![image](./18.png)

 canvas :The HTML <`canvas`> element is used to draw graphic on web page

 ## What is canvas HTML?

-  The <`canvas`> element is only a container for graphics. You must use JavaScript to actually draw the graphics.

- Canvas has several methods for drawing paths, boxes, circles, text, and adding images.

- Canvas is supported by all major browsers.

here is an example

```html
<!DOCTYPE html>
<html>
<body>

<canvas id="myCanvas" width="200" height="100" style="border:1px solid #000000;">
Your browser does not support the HTML canvas tag.
</canvas>

</body>
</html>
```
output

![image](./19.png)

## differences canvas and svg 

| Feature             | **SVG (Scalable Vector Graphics)**        | **Canvas (HTML5)**                          |
| ------------------- | ----------------------------------------- | ------------------------------------------- |
| **Rendering type**  | Vector-based                              | Raster (pixel-based)                        |
| **Resolution**      | Resolution-independent (scales perfectly) | Resolution-dependent (can blur when scaled) |
| **DOM integration** | Each shape is a DOM element               | Single `<canvas>` element                   |
| **Interactivity**   | Built-in (events per element)             | Manual (math-based hit detection)           |
| **Performance**     | Better for fewer, complex objects         | Better for many, fast-changing objects      |
| **Animation**       | CSS, SMIL, JS                             | JavaScript only                             |
| **Styling**         | CSS supported                             | No CSS support                              |
| **Accessibility**   | Screen-reader friendly                    | Not accessible by default                   |
| **Memory usage**    | Higher (DOM overhead)                     | Lower (bitmap only)                         |
| **Text rendering**  | High quality, selectable                  | Drawn pixels, not selectable                |
| **Redraw behavior** | Automatic on changes                      | Must redraw entire scene                    |
| **Use cases**       | Icons, charts, diagrams, maps             | Games, simulations, video effects           |
| **Exportability**   | Can save as `.svg`                        | Must convert to image                       |
| **Learning curve**  | Easier for UI                             |                 |



### Q.18 Explain the concept of web storage in HTML5
Web Storage in HTML5 is a client-side mechanism that allows web applications to 
store data directly in the user’s browser in the form of key–value pairs. It provides a more efficient, flexible, and secure alternative to cookies for storing non-sensitive data.

## Type of web storage
  
  HTML5 defines two main web storage objects

 #### 1  local storage

 -   Stores data persistently


- Data remains available even after:

- Browser is closed

- Computer is restarted

- Data is shared across all tabs/windows of the same origin (domain + protocol)

- Example use cases

#### 2 sessions storage

- Stores data only for the current browser session

- Data is cleared when:

- nThe browser tab or window is closed

- Data is unique per tab

### Q.19 What is the comment in HTML and its type and usage?

### HTML Comment

An **HTML comment** is a piece of text used to add notes or explanations in HTML code that are **ignored by the browser** and **not displayed** on the web page. Comments help developers understand, organize, and maintain the code.

---

## Syntax of HTML Comment

```html
<!-- This is an HTML comment -->
```

---

## Types of HTML Comments

HTML supports **one main type** of comment, but it is commonly used in different ways:

### 1. Single-line Comment

Used to comment one line of code or a short note.

```html
<!-- This is a single-line comment -->
```

**Usage:**

* Explain a specific line
* Add short notes for developers

---

### 2. Multi-line Comment

Used to comment multiple lines of code or long descriptions.

```html
<!--
This is a multi-line comment.
It can span across several lines.
-->
```

**Usage:**

* Document sections of code
* Temporarily disable blocks of HTML
* Add detailed explanations

---

## Usage of HTML Comments

1. **Code documentation**

   * Helps developers understand the purpose of code blocks

2. **Debugging**

   * Temporarily hide HTML elements during testing

3. **Code organization**

   * Separate sections of a web page

```html
<!-- Header Section -->
<header>...</header>

<!-- Main Content -->
<main>...</main>
```

4. **Collaboration**

   * Helps teams communicate within the code

---

## Important Notes

* Comments are **not visible** on the web page but **can be seen in page source**
* Do **not place comments inside HTML tags** (may cause errors)
* Avoid writing sensitive information in comments

---

## Summary

An HTML comment is written using `<!-- -->`, is not displayed in the browser, and is used for documentation, debugging, and improving code readability. HTML comments can be single-line or multi-line.

If you want, I can also provide an **exam-oriented answer**, **short notes**, or **MCQs** for practice.

### Q.20 What are the empty elements?

### Empty Elements in HTML

**Empty elements** in HTML are elements that **do not have any content** and **do not require a closing tag**. They consist of a **single tag only**.

---

## Key Features of Empty Elements

* No inner content (no text or child elements)
* No closing tag
* Also called **void elements**
* Written as a single self-contained tag

---

## Common Empty Elements in HTML

| Element    | Description                           |
| ---------- | ------------------------------------- |
| `<br>`     | Inserts a line break                  |
| `<hr>`     | Creates a horizontal line             |
| `<img>`    | Displays an image                     |
| `<input>`  | Accepts user input                    |
| `<meta>`   | Provides metadata                     |
| `<link>`   | Links external resources (CSS, icons) |
| `<base>`   | Sets base URL                         |
| `<area>`   | Defines clickable area in image map   |
| `<col>`    | Column properties in tables           |
| `<embed>`  | Embeds external content               |
| `<source>` | Media source                          |
| `<track>`  | Text tracks for media                 |
| `<wbr>`    | Word break opportunity                |

---

## Examples

```html
<br>
<hr>
<img src="photo.jpg" alt="My Photo">
<input type="text">
```

---

## Important Notes

* In HTML5, **self-closing slashes (`/>`) are optional**
* Empty elements **cannot contain content**
* Attributes can be added, but no closing tag is used

---

## Summary

Empty elements are HTML elements without content and closing tags. They are used to insert media, line breaks, metadata, and user input fields.

---

### Q.21 Whatis the advantage of collapsing white space?

#### Advantage of Collapsing White Space (in HTML)

**Collapsing white space** means that the browser **treats multiple spaces, tabs, and line breaks as a single space** when displaying HTML content.

---

### Advantages of Collapsing White Space

### 1. Cleaner Page Display

Extra spaces and line breaks in HTML code **do not affect the visual layout**, keeping text neat and readable on the webpage.

---

#### 2. Easier Code Formatting

Developers can freely use spaces, tabs, and new lines to **indent and organize code** without changing how content appears in the browser.

---

#### 3. Smaller File Size

Collapsing white space helps reduce unnecessary characters, which can **improve page loading performance**.

---

#### 4. Consistent Rendering

Ensures **uniform text appearance** across different browsers, regardless of how spacing is written in the HTML source.

---

## Example

```html
<p>Hello        World</p>
```

**Output:**

```
Hello World
```

---

## Summary

The main advantage of collapsing white space is that it allows developers to write well-formatted HTML code while the browser displays clean and consistent text with only single spaces.

---

### Q.22 What is hyper linlk? what its need?

### Hyperlink in HTML

A **hyperlink** is an element in HTML that allows you to **jump from one web page to another**, or to a specific section of a page, or even to a resource like an image, file, or email. It is the foundation of the web, enabling **navigation between web pages**.

---

## Need of Hyperlinks

1. **Navigation:** Hyperlinks let users move between pages and websites easily.
2. **Connecting Resources:** Links can connect to documents, images, or other media.
3. **Improving User Experience:** Helps users find related content quickly.
4. **SEO (Search Engine Optimization):** Hyperlinks improve search engine indexing.
5. **Email & Downloads:** Links can open email clients (`mailto:`) or download files.

---

## HTML Syntax

```html
<a href="URL">Link Text</a>
```

* `<a>` is the **anchor tag**.
* `href` (Hypertext Reference) specifies the destination URL.
* `Link Text` is the clickable part.

---

## Examples

### 1. Link to another web page

```html
<a href="https://www.google.com">Go to Google</a>
```

### 2. Link to a section within the same page

```html
<a href="#section1">Go to Section 1</a>

<h2 id="section1">Section 1</h2>
```

### 3. Link to email

```html
<a href="mailto:example@example.com">Send Email</a>
```

### 4. Link to download a file

```html
<a href="file.pdf" download>Download PDF</a>


```
### Q.23 What is the need of alt tag in image tag?

### Need of `alt` Attribute in the `<img>` Tag

The `alt` attribute in an HTML `<img>` tag provides **alternative text** for an image. This text is displayed **if the image cannot be loaded**, and it is also **used by screen readers** to make the web accessible.

---

## Reasons / Need for `alt` Tag

1. **Accessibility**

   * Helps visually impaired users understand the content of images via **screen readers**.

2. **Fallback for Broken Images**

   * If the image cannot be displayed (broken link or slow connection), the **alt text** is shown instead.

3. **SEO (Search Engine Optimization)**

   * Search engines read the alt text to **understand the content of the image**, improving search visibility.

4. **Better User Experience**

   * Provides context to users if images fail to load.

---

## Syntax

```html
<img src="image.jpg" alt="Description of the image">
```

### Q.24 What is difference between HTML and XHTML?

### Difference Between HTML and XHTML

HTML and XHTML are both markup languages used to create web pages, but they have important differences in **syntax, rules, and compatibility**.

---

| Feature                                 | HTML                                                 | XHTML                                                        |
| --------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------ |
| **Full Form**                           | HyperText Markup Language                            | eXtensible HyperText Markup Language                         |
| **Syntax Rules**                        | Less strict, forgiving of errors                     | Strict, must follow XML rules                                |
| **Case Sensitivity**                    | Tag names are **not case-sensitive** (`<p>` = `<P>`) | Tag names must be **lowercase** (`<p>`)                      |
| **Closing Tags**                        | Optional for some elements (`<br>`, `<img>`)         | Mandatory or self-closing (`<br />`, `<img />`)              |
| **Attribute Quotation**                 | Quotes are optional in some cases                    | All attribute values **must be quoted** (`alt="text"`)       |
| **Document Type Declaration (Doctype)** | Optional in HTML5                                    | Mandatory in XHTML                                           |
| **Error Handling**                      | Browsers try to display page even with errors        | Browsers may **not display** page if XML rules are violated  |
| **Compatibility**                       | Works with all browsers                              | Works with XML parsers and browsers supporting XHTML         |
| **Media Type**                          | text/html                                            | application/xhtml+xml (can also use text/html in some cases) |

---

## Key Points

* **HTML** is flexible, easy for beginners, and widely supported.
* **XHTML** is stricter and XML-based, ensuring cleaner code and better error checking.
* XHTML is ideal for **data exchange** and **applications that require XML compatibility**.

---

## Example

**HTML**

```html
<img src="logo.png" alt="Logo">
```

**XHTML**

```html
<img src="logo.png" alt="Logo" />
```

### Q.25 What is the difference between the absolute and relative URL?

### Absolute vs Relative URL (Short Version)

| Feature         | Absolute URL                        | Relative URL                       |
| --------------- | ----------------------------------- | ---------------------------------- |
| **Definition**  | Full path including domain          | Path relative to current page      |
| **Example**     | `https://www.example.com/page.html` | `page.html`                        |
| **Use**         | External links                      | Internal site links                |
| **Portability** | Works anywhere                      | Only works within same site/folder |
| **Maintenance** | Harder if domain changes            | Easier if site structure remains   |

**Key Points:**

* **Absolute URL** → full path, used for external links.
* **Relative URL** → short path, used for internal links.

### Q.26  What is the role of action attribute in HTML forms?

The action atribute defines the action to be perfomed when the form is submited.
 usually,the form data is sent to a file on the server  when the user clicks on the submit button.

 ###  What it does

 - it defines thre url (endpoint) that will recive and process the forms' data
 - when the user click  a submit button, the browser send the form data to the url in action.

 here is an example

 ``` html
 <h2>form action</h2><hr>

  <form action="submit.html">
    <input type="text"name="name"placeholder="name"><br><br>
    <input type="submit " value="submit">

  </form>

 ```
 output

  ![image](./20.png)

  Click the "Submit" button and the form-data will be sent to a page on the server called "action_page.php".

  ### Q.27 What is the role of method attribute in HTML FORMS?

  In HTML forms, the method attribute defines how the form data is sent from the browser to the server. It plays a critical role in data transmission, security, and server-side handling.

  here is an example

  ```html
  <h1>The form method="get" attribute</h1>

<form action="/action_page.php" method="get" target="_blank">
  <label for="fname">First name:</label>
  <input type="text" id="fname" name="fname"><br><br>
  <label for="lname">Last name:</label>
  <input type="text" id="lname" name="lname"><br><br>
  <input type="submit" value="Submit">
</form>

<p>Click on the submit button, and the input will be sent to a page on the server called "action_page.php".</p>

  ```


ouput

![image](./21.png)


![image](./23.png)


### Q.28 What is grouping tag in HTML?

in HTML grouping tag are used to group related content together to improve stracture,readability,and accessibility.

| **Tag**     | **Purpose**                         |
| ----------- | ----------------------------------- |
| `<div>`     | Generic block-level container       |
| `<span>`    | Generic inline container            |
| `<p>`       | Groups text into a paragraph        |
| `<section>` | Groups related content with a theme |
| `<article>` | Self-contained content              |
| `<header>`  | Introductory content                |
| `<footer>`  | Ending content                      |
| `<nav>`     | Groups navigation links             |
| `<main>`    | Main content of page                |
| `<aside>`   | Side content                        |


here is some examples 

```html
<div class="container">
  <h1>Title</h1>
  <p>Content here</p>
</div>



```
here  we used <`select`> 




<select name="fruits">
  <option>Apple</option>
  <option>Banana</option>
  <option>Mango</option>
</select>


### Q.29 What is accessiblity in HTML

Accessibility in HTML is the practice of creating web pages that everyone, including people with disabilities, can access and use effectively.



---

## **Accessibility in HTML – Summary**

**Definition:**

> Designing web pages so that **all users, including those with disabilities**, can access and use the content effectively.

---

### **Key Features**

1. **Semantic HTML** – Use tags like `<header>`, `<nav>`, `<main>`, `<section>` for clear structure.
2. **Alt Text for Images** – `<img alt="description">` for visually impaired users.
3. **Form Labels** – `<label>` for input fields to help screen readers.
4. **Keyboard Navigation** – All interactive elements accessible via Tab key.
5. **ARIA Attributes** – Add roles and alerts for assistive technologies.
6. **Readable Text & Contrast** – Use clear fonts, sizes, and sufficient color contrast.

---

**Purpose:**

* Make content **perceivable, operable, understandable, and robust**
* Follow **WCAG guidelines**

---

**Exam-Friendly One-Liner:**

> Accessibility in HTML ensures that web pages are **usable by everyone, including people with disabilities**.

---

If you want, I can also make a **super-short visual cheat sheet** for HTML accessibility that’s perfect for last-minute exam revision.

Do you want me to do that?











    







































   
  































 

 








        
            
    
    


 




