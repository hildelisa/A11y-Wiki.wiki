## Accessible images

**Images must have text alternatives that describe the information or function represented by them.**

This tutorial demonstrates how to provide appropriate text alternatives based on the purpose of the image.
### Informative images
Informative images convey a simple concept or information that can be expressed in a short phrase or sentence.
#### Example of informative images
<p>
	<img src="phone.png" alt="Telephone:"> 0123 456 7890
</p>
<p>
	<img src="fax.png" alt="Fax:"> 0123 456 7891
</p>
![Push the cap down and turn it counter-clockwise (from right to left)](https://www.w3.org/WAI/tutorials/img/counter-clockwise-541e1b2e.jpg)

```
<p>
<img src="phone.png" alt="Telephone:"> 0123 456 7890
</p>
<p>
<img src="fax.png" alt="Fax:"> 0123 456 7891
</p>
```

### Decorative images
Decorative images don’t add information to the content of a page. For example, the information provided by the image might already be given using adjacent text, or the image might be included to make the website more visually attractive.
In these cases, a null (empty) `alt` text should be provided (`alt=""`) so that they can be ignored by assistive technologies, such as screen readers.

### Functional images
Functional images are used to initiate actions rather than to convey information. They are used in buttons, links, and other interactive elements. The text alternative for the image should convey the action that will be initiated (the purpose of the image), rather than a description of the image.

### Images of text
Images of text display text that is intended to be read. With the current CSS capabilities in most web browsers, it is good design practice to use actual text that is styled with CSS rather than image-based text presentation.

### Complex images
Complex images contain substantial information – more than can be conveyed in a short phrase or sentence. These are typically:

* graphs and charts, including flow charts and organizational charts;
* diagrams and illustrations where the page text relies on the user being able to understand the image;
* maps showing locations or other information such as weather systems.
In these cases, a two-part text alternative is required. The first part is the short description to identify the image and, where appropriate, indicate the location of the long description. The second part is the long description – a textual representation of the essential information conveyed by the image. The following examples show different approaches that can be used to provide such short and long descriptions.

### Groups of images
Sometimes groups of images are used together to represent one piece of information. For example, a collection of star icons that together represent a rating. In this case, only one of the images needs a text alternative to describe the entire collection, while the other images have a null (empty) alt attribute so that they are ignored by assistive technology.
In other cases, a group of images may represent a collection of related images. For example, showing a collection of art impressions that are thematically related. In this case, each image needs its text alternative that describes it individually, as well as its relationship within the group.

### Image maps
A client-side image map is an image divided into selectable regions defined by `<area>` elements (“hotspots”) that allow user interaction. Usually, the selectable regions are links to other pages. For image maps, text alternatives are needed on both the `<img>` element itself (to convey the informative context) and on each of the `<area>` elements (to convey the link destination or the action that will be initiated if the link is followed).
