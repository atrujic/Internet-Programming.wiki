# Assignment #1 - Website design

## Abstract
This project is a one-page tribute website for the best football player, Lionel Messi. The website is made using HTML and CSS only, without any third party libraries or JavaScript. 

## Introduction
HTML (Hyper-Text Markup Language) is the standard markup language for Web pages. HTML elements are the building blocks of HTML pages and are represented by <> tags. <br />
CSS (Cascading Style Sheets) describes how HTML elements are to be displayed on screen, paper, or in other media. CSS can control the layout of multiple web pages all at once and is usually stored in external CSS file. <br />
The list of tags used for this project: <br />
`<!DOCTYPE html>` - All HTML documents must start with a document type declaration: `<!DOCTYPE html>`. It tells browser that the file it is about to read is indeed HTML file. <br />
`<html></html>` - html tag represents the root of an HTML document, and it is container for all other HTML elements (except for `<!DOCTYPE html>`) <br />
`<head></head>` - head element is a container for metadata (data about data) and is placed between the `<html>` tag and the `<body>` tag. <br />
`<meta charset="UTF-8" />`- The charset attribute specifies the character encoding for the HTML document, in this case it is UTF-8. <br />
`<meta name="viewport" content="width=device-width, initial-scale=1.0" />` - This tag gives the browser instructions on how to control the page's dimensions and scaling. <br />
`<link rel="stylesheet" href="style.css" />` - The `<link>` tag defines the relationship between the current document and an external resource. In this case, it defines the relationship between index.html and external style.css file. <br />
`<link href="https://fonts.googleapis.com/css2?family=Raleway:ital,wght@0,500;1,300&family=Righteous&display=swap" rel="stylesheet"/>` - This link tag loads google fonts from fonts.googleapis.com, so we can use this specific font on our website. <br />
`<title></title>` - The `<title>` tag defines the title of the document. The title must be text-only, and it is shown in the browser's title bar or in the page's tab.
`<body></body>` - The `<body>` tag defines the document's body, and it contains all the contents of an HTML document, such as headings, paragraphs, images, hyperlinks, tables, lists, etc. There can only be one `<body>` element in an HTML document. <br />
`<div></div>` - The `<div>` tag defines a division or a section in an HTML document. This tag is used as a container for HTML elements - which is then styled with CSS or manipulated with JavaScript. <br />
`<h1></h1>` - `<h1> to <h6>` tags are used to define HTML headings. <br />
`<img src="./images/messi.jpg" alt="Lionel Messi" class="img" />` - The `<img>` tag is used to embed an image in an HTML page. It has 2 required attributes: <br />
src - Specifies the path to the image <br />
alt - Specifies an alternate text for the image, if the image for some reason cannot be displayed <br />
`<p></p>`- The `<p>` tag defines a paragraph. <br />
`<a href="https://en.wikipedia.org/wiki/Lionel_Messi" target="_blank">` - The `<a>` tag defines a hyperlink, which is used to link from one page to another. The most important attribute of the <a> element is the href attribute, which indicates the link's destination. <br />
`<footer></footer>` -The `<footer>` tag defines a footer for a document or section. 

## Methodology
### Tools used for development
To develop this website we used HTML and CSS, which are the fundamental tools for building websites. As an IDE (Integrated Development Environment), I used Visual Studio Code which helps write HTML and CSS faster as it has auto-completion built in. Usage of Visual Studio Code or any other IDE is not required, as HTML and CSS can both be written in notepad. 
### System Requirements 
There are no minimum system requirements for developing HTML; you can do it in any text editing program with any type of computer and any operating system. For testing purposes, you will need an HTML5-compliant Web browser application. The latest versions of Google Chrome and Firefox (both freely available online) will work fine for this, as will Internet Explorer 9 or higher.
### Environmental Requirements
There are no Environmental Requirements as HTML and CSS will work on any Operating System. 
### Data used
Data used for this website is a basic information about Lionel Messi, which you can find it anywhere on the internet. Specifically, I pulled out data from Wikipedia. 
### Purpose of the development
Purpose for developing this website is getting familiar with HTML and CSS, as well as paying the tribute to the best football player. 

## Results
![Full-Page screenshot](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%231/Documentation/full-page.png)

### Styling for h1 tag
Before: ![h1 before](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%231/Documentation/h1-before.png)
Styles applied: <br /> ![Styles applied](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%231/Documentation/h1-styles.png) <br />
After: <br /> ![After applying styles](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%231/Documentation/h1-after.png)

### Styling for img tag
Before: ![Img before](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%231/Documentation/img-before.png)
Styles applied: <br /> ![Styles Applied](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%231/Documentation/img-styles.png) <br />
After: <br /> ![Img after](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%231/Documentation/img-after.png)

### Styling for div - tribute text
Before: ![Tribute before](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%231/Documentation/tribute-before.png)
Styles applied: <br /> ![Styles applied](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%231/Documentation/tribute-styles.png) <br />
After: <br /> ![Tribute after](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%231/Documentation/tribute-after.png)

### Styling for div - social media links
Before: ![Social before](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%231/Documentation/social-before.png)
Styles applied: <br /> ![Styles applied](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%231/Documentation/social-styles.png) <br />
After: <br /> ![Tribute after](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%231/Documentation/social-after.png)

### Styling for footer
Before: ![Footer before](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%231/Documentation/footer-before.png)
Styles applied: <br /> ![Styles applied](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%231/Documentation/footer-styles.png) <br />
After: <br /> ![Tribute after](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%231/Documentation/footer-after.png)

## Conclusion
In this project we made a simple website about Lionel Messi, using HTML and CSS. We described what each tag used on the website is used for and how to style it using CSS.

## Future Work 
Future work can include adding more content to the website, adding new tags and even including JavaScript to make the website dynamic.

## References 
HTML. Retrieved September 20, 2020, from https://www.w3schools.com/ <br />
Lionel Messi. (2020, September 18). Retrieved September 21, 2020, from https://en.wikipedia.org/wiki/Lionel_Messi