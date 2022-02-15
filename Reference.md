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
* System.Drawing.Image Image
* byte[] ImageAsArray
* float X
* float? Y
* float Width
## Methods
* ImageObject SetPosition(float X, float? Y, float Width)

# LineObject
## Properties
* float X
* float Y
* float? XTo
* float? YTo
* float LineWidth
* iText.Kernel.Colors.Color Color
## Methods
* LineObject SetPosition(float X, float Y, float? Xto, float? YTo)
* LineObject Set(float LineWitdh, iText.Kernel.Colors.Color Color)

# NewPageObject
## Properties
None
## Methods
None

# PageNumberObject
## Properties
* string Template  - default = 'Page {0}' - adapt it to your needs
* float X
* float Y
## Methods

# RectangleObject
## Properties
* float X
* float Y
* float XTo
* float YTo
* float LineWidth
* iText.Kernel.Colors.Color LineColor
* iText.Kernel.Colors.Color FillColor
* int Borders
## Methods

# SectionObject
## Properties
None
## Methods
* SectionObject Add(IPdfObject pdfElement)
* SectionObject Add(string Text, float X, float Y , Style Style = null, iText.Layout.Properties.TextAlignment TextAlignment = TextAlignment.LEFT)

# TableObject
## Properties
* IEnumerable<object> DataSource
* float? Y
* string Tabs
* Style Style
* object[] HeaderTexts
* Style HeaderStyle
* int HeaderBorders
* object[] FooterTexts
* Style FooterStyle
* int FooterBorders
* bool RepeatHeaderOnNewPage
## Methods
* TableObject SetHeaders(object[] Texts, Style Style=null, int? Borders=null)
* TableObject SetFooters(object[] Texts, Style Style = null, int? Borders=null)
* TableObject SetTabs(string Tabs)
* TableObject SetStyle(Style Style)
* TableObject SetDataSource(IEnumerable<object> Data)
* TableObject Set(bool? RepeatHeaderOnNewPage=null)
* TableObject SetPosition(float? Y=null)
# TextObject
## Properties
* float X
* float? Y
* Style Style
* string Text
* iText.Layout.Properties.TextAlignment TextAlignment
## Methods
None
# VerticalSkipObject
## Properties
* float YDelta
## Methods
None

# Notes
## Borders
Border (int) : Top=1, Bottom=2, Left=4 and Right=8
Make the sum of the wanted borders Example: all=1+2+3+4 = 15, Top&Bottom=1+2=3
