# PolarPdf
## Properties
* float CurrentYPosition
* float TopYPosition 
* float BottomYPosition 
* float InterLineDistance 
* Section PageLayout 
* Style Header1 
* Style Header2 
* Style DefaultStyle 
* Style SmallStyle
## Methods
* PolarPdf SetInterLineDistance(float InterLineDistance)
* PolarPdf SetTopYPostition(float Y)
* PolarPdf SetPageLayout(SectionObject PageLayout)
* PolarPdf Add(IPdfObject pdfObject)
* PolarPdf Add(string Text, float X, float? Y = null, Style Style = null, iText.Layout.Properties.TextAlignment TextAlignment=TextAlignment.LEFT)
* PolarPdf Add(IEnumerable<object> data, string Tabs, float? Y=null, object[] HeaderTexts=null, object[] FooterTexts=null, Style DetailStyle=null, Style HeaderStyle=null, Style FooterStyle=null, int BordersHeader=0)
* Add(byte[] ImageAsArray, float X, float Width, float? Y=null)
* void SaveAs(string FileName)
* byte[] SaveAsStream()

# Style
## Properties
* float FontSize
* string FontName
* bool IsBold
* bool IsItalic
## Methods
* Style SetBold()
* Style SetItalic()

# ImageObject
## Properties
## Methods

# LineObject
## Properties
## Methods

# NewPageObject
## Properties
## Methods

# PageNumberObject
## Properties
## Methods

# REctangleObject
## Properties
## Methods

# ImageObject
## Properties
## Methods
