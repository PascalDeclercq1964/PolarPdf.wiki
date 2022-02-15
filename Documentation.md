Polar pdf uses an A4 document format and its important to know that the size is 594x842 pixels (WxH).

## Objects
Objects need to be added to generate a pdf. 
Available objects are:
* Text - shows a text
* Line - draws a line
* Table - show tabular data - see further
* Rectangle - draws a rectangle
* Image - show an image
* Pagenumber - shows the pagenumber
* NewPage - forces a new page
* VerticalSkip - moves the currentYposition
* Section - group of objects

### Section object
The Section object is a group of other objects that needs to be repeated and is mainly used to define the page layout (see further)


## Styles
When constructed, a report has these 4 Arial-based styles:
* Header1 (16px)
* Header2 (14px)c
* DefaultStyle (12px)
* SmallStyle (8px)  

You can adapt and replace them and use the styles on the text and table object. By default, the defaul

`myPdf.Header2.IsBold=true;  //Makes the header2 style bold by default`  

`TableObject headerinfo = new TableObject(...)
                .SetHeaders(..., Style: myPdf.DefaultStyle.SetBold());  //Uses the bolded defaultstyle (but the defaultstyle remains unchanged)`
  
## Page layout
Create a section object and fill it with the objects that need to be repeated on each page.
Assign the section to the reports 'PageLayout' property. The objects in the section will be applied on each new page. 

## Vertical position
**Important** : the base position 0,0 of a page is the lower left corner!

A polar pdf keeps track of the current vertical position on the page and will start an object at that position if the object doesn't have a Y position specified.

The current vertical position is lowered each time an object is rendered and if needed a new page is generated.

The actual page-body-space can be set by using the TopYPosition and BottomYPosition properties. They default to 800 and 50 pixels.
