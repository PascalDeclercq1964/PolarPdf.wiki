`PolarPdf.PolarPdf myPdf= new PolarPdf.PolarPdf();`

To add a title  
`myPdf.Add("My first polar pdf report", 50);`

Underline the title  
`myPdf.Add(new LineObject().SetPosition(50, 780, 544, null));`

Add a table with header texts - positions are 50, 200 and 400 - last column is right aligned  
`myPdf.Add(demoData, "50,200,400R", HeaderTexts:new string[]{ "Name", "Favorite fruit", "Balance"});`

Add a table at the bottom of the page  
`myPdf.Add(new TableObject(new string[] { "My first report", "Polar pdf demo", "Not too bad!" }, "50, 300C, 544R").SetPosition(50));`

Save the pdf  
`myPdf.SaveAs("c:\\temp\\polarpdf\\HowToDemo.pdf");`
