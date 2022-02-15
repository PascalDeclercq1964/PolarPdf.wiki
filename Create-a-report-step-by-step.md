Create an instance of PolarPdf and put a title with X=50 pixels  
`            PolarPdf.PolarPdf myPdf = new PolarPdf.PolarPdf();  
            myPdf.Add("My first polar pdf report", 50);`


Make the header bigger and bold by using the Header2 style  
`            myPdf.Add("My first polar pdf report", 50, Style: myPdf.Header2.SetBold());`

Draw a horizontal line under the header  

Add the pagenumber and a footer  

Add a table with some data  
'            PolarPdf.PolarPdf myPdf = new PolarPdf.PolarPdf();

            SectionObject sectionObject = new SectionObject { };
            sectionObject
                .Add(new TextObject { Text = "My first polar pdf report", X = 50, Y= 800, Style = myPdf.Header2.SetBold() })
                .Add(new LineObject().SetPosition(50, 780, 544, null))
                .Add(new PageNumberObject { X = 500, Y = 800 })
                .Add(new TableObject(new string[] { "My first report", "Polar pdf demo", "Not too bad!" }, "50, 300C, 544R").SetPosition(50));
            myPdf.PageLayout = sectionObject;

            var demoData = Newtonsoft.Json.JsonConvert.DeserializeObject<List<dynamic>>(Resource1.DemoPersons)
                .Select(x=>new { x.name, x.favoriteFruit, x.balance});
           
            myPdf.Add(demoData, "50,200,400R", HeaderTexts:new string[]{ "Name", "Favorite fruit", "Balance"});

            
            myPdf.SaveAs("c:\\temp\\polarpdf\\HowToDemo.pdf");'

Now the tabledata overlaps with the pagelayout. Set the page body:  
`          myPdf
                 .SetTopYPostition(760)
                 .SetBottomYPostition(80);'

Finally make the header of the table data bold and add a footer with the total Balance.  
`    myPdf.Add(demoData, "50,200,400R", HeaderTexts:new string[]{ "Name", "Favorite fruit", "Balance"}, HeaderStyle:myPdf.Header2.SetBold(), FooterTexts: new object[]{"", "", demoData.Sum(x=>x.balance).ToString("0.00") });
`