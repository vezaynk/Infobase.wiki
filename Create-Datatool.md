# Creating a New Datatool
Creating a data tool is a relatively straight-forward process, as long as it is done properly without trying to do something which the tool was not designed for.
For the purposes of simplicity, this document will outline the process to create a new data tool in full. The data tool will be CMSIF. The end-result produced by this guide is likely to not be the desired result, but the information leading up to it will allow you to do it properly.

# Running the Model Generator
In order to create a new data tool, you will need to be working with the source files (Clone the repository if not in your possession already). The project of interest will be in the `Model-Generator` folder. Open it and run the generator using `dotnet run`.

```sh
$ cd Model-Generator
$ dotnet run
ERROR(S):
  Required option 'd, dataset' is missing.
  Required option 'f, file' is missing.
  Required option 'c, connection' is missing.

  -l, --load               (Default: true) Set if you want data to be loaded into the database

  -g, --generate           (Default: false) Set if you want new models to be generated for this dataset

  -d, --dataset            Required. Set the name of the dataset to operate on

  -f, --file               Required. Set the path to the CSV to use

  -c, --connection         Required. Set connection string to use for the database

  -t, --translatefrench    Set french file to use for translations

  --help                   Display this help screen.

  --version                Display version information.
```

In order to generate a data tool, we need to supply 3 arguments: The dataset name, the file for the dataset, the instruction to generate the tool, and optionally the french translation file.

```sh
$ dotnet run -- --generate \
                -f CMSIF.csv \
                -d CMSIF \
                -c "Host=localhost;Port=5432;Database=CMSIF2;Username=postgres;SslMode=Prefer;Trust Server Certificate=true;" # Example connection string
```

When prompted to continue, do so and wait for the master entity to generate. Open it.

<details>
<summary>File: Models/Contexts/CMSIF/Master.cs</summary>
<pre><code>
// File: Models/Contexts/CMSIF/Master.cs
// This file was written by a tool
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Models.Metadata;
using System.ComponentModel.DataAnnotations;

namespace Models.Contexts.CMSIF {
    public class Master {
        /**
            It is important to not forget to use the following annotations also (Cut and paste as necessary).`
            If the needed data column is derivable, include it in the generate data models later.

            ** Data Properties **
                [CVRangeUpper]
                [CVRangeLower]
                [CVValue]
                [CVInterpretation] (May be derivable based on where the CV falls relative to CV Ranges)
                
                [PointAverage]
                [PointUpper]
                [PointLower]
                
                [UnitShort]
                [UnitLong] (Can be figured out by looking at UnitShort)

                [DataLabelTable]
                [DataLabelChart]

                [Title]                

            ** Filters **
                [Filter(0)] <- Top level
                [Filter(1)]
                [Filter(...)]
                [Filter(5)] <- Third to last level: Contains information common to all breakdowns within it (i.e. source, population, etc)
                [Filter(6)] <- Second to last level: Data breakdown (by sex, by age, etc)
                [Filter(7)] <- Last level: Point (actual data)

            ** Display properties **
                [Text("Visible Text", "en-ca/fr-ca")] <- This text will be show alongside wherever the contents appear. (Directed by [ShowOn(...)])
                [ShowOn(TextAppearance.Filter)] <- Implicitly applied when using [Filter(...)], do not use
                [ShowOn(TextAppearance.MeasureDescription)] <- Appears in measure description tables
                [ShowOn(TextAppearance.Notes)] <- Appears in the notes section in the data tool
        **/
        [Key]
        public int Index { get; set; }

        /** Modify below to resolve to valid data. These can also be adjusted from the generated models if you want them to be derived later **/
        [Title]
        public string Title => null;
        [CVInterpretation]
        public int CVInterpretation => 0;
        [CVValue]
        public double? CVValue => null;
        [CVRangeUpper]
        public double? CVRangeUpper => null;
        [CVRangeLower]
        public double? CVRangeLower => null;
        [PointAverage]
        public double? PointAverage => null;
        [PointUpper]
        public double? PointUpper => null;
        [PointLower]
        public double? PointLower => null;
        [UnitShort]
        public string UnitShort => null;
        [UnitLong]
        public string UnitLong => null;
        [DataLabelTable]
        public string DataLabelTable => null;
        [DataLabelChart]
        public string DataLabelChart => null;
        [Aggregator]
        public bool Aggregator => false;
        [Include]
        public bool Include => true;


        /** Modify below to mark filters with their levels and text to display**/
        [Text("Obs", "en-ca")]
        [Text("Obs", "fr-ca")]
        [CSVColumn("Obs")]
        public string ColObs { get; set; }
        
        [Text("Domain", "en-ca")]
        [Text("Domain", "fr-ca")]
        [CSVColumn("Domain")]
        public string ColDomain { get; set; }
        
        [Text("Indicator", "en-ca")]
        [Text("Indicator", "fr-ca")]
        [CSVColumn("Indicator")]
        public string ColIndicator { get; set; }
        
        [Text("Measures", "en-ca")]
        [Text("Measures", "fr-ca")]
        [CSVColumn("Measures")]
        public string ColMeasures { get; set; }
        
        [Text("Data Breakdowns", "en-ca")]
        [Text("Data Breakdowns", "fr-ca")]
        [CSVColumn("Data Breakdowns")]
        public string ColDataBreakdowns { get; set; }
        
        [Text("Disaggregation", "en-ca")]
        [Text("Disaggregation", "fr-ca")]
        [CSVColumn("Disaggregation")]
        public string ColDisaggregation { get; set; }
        
        [Text("nObs", "en-ca")]
        [Text("nObs", "fr-ca")]
        [CSVColumn("nObs")]
        public string ColNObs { get; set; }
        
        [Text("Percent", "en-ca")]
        [Text("Percent", "fr-ca")]
        [CSVColumn("Percent")]
        public string ColPercent { get; set; }
        
        [Text("CI_low_95", "en-ca")]
        [Text("CI_low_95", "fr-ca")]
        [CSVColumn("CI_low_95")]
        public string ColCILow95 { get; set; }
        
        [Text("CI_Upper_95", "en-ca")]
        [Text("CI_Upper_95", "fr-ca")]
        [CSVColumn("CI_Upper_95")]
        public string ColCIUpper95 { get; set; }
        
        [Text("CV", "en-ca")]
        [Text("CV", "fr-ca")]
        [CSVColumn("CV")]
        public string ColCV { get; set; }
        
        [Text("CV_Interpretation", "en-ca")]
        [Text("CV_Interpretation", "fr-ca")]
        [CSVColumn("CV_Interpretation")]
        public string ColCVInterpretation { get; set; }
        
        [Text("Label_", "en-ca")]
        [Text("Label_", "fr-ca")]
        [CSVColumn("Label_")]
        public string ColLabel { get; set; }
        
        [Text("Source", "en-ca")]
        [Text("Source", "fr-ca")]
        [CSVColumn("Source")]
        public string ColSource { get; set; }
        
        [Text("Notes", "en-ca")]
        [Text("Notes", "fr-ca")]
        [CSVColumn("Notes")]
        public string ColNotes { get; set; }
        
        [Text("Population 2", "en-ca")]
        [Text("Population 2", "fr-ca")]
        [CSVColumn("Population 2")]
        public string ColPopulation2 { get; set; }
        
        [Text("NW", "en-ca")]
        [Text("NW", "fr-ca")]
        [CSVColumn("NW")]
        public string ColNW { get; set; }
        
        [Text("Measure", "en-ca")]
        [Text("Measure", "fr-ca")]
        [CSVColumn("Measure")]
        public string ColMeasure { get; set; }
        
        [Text("Definition", "en-ca")]
        [Text("Definition", "fr-ca")]
        [CSVColumn("Definition")]
        public string ColDefinition { get; set; }
        
        [Text("Data Source", "en-ca")]
        [Text("Data Source", "fr-ca")]
        [CSVColumn("Data Source")]
        public string ColDataSource { get; set; }
        
        [Text("Data Available", "en-ca")]
        [Text("Data Available", "fr-ca")]
        [CSVColumn("Data Available")]
        public string ColDataAvailable { get; set; }
        
        [Text("Population", "en-ca")]
        [Text("Population", "fr-ca")]
        [CSVColumn("Population")]
        public string ColPopulation { get; set; }
        
        [Text("Estimate Calculation", "en-ca")]
        [Text("Estimate Calculation", "fr-ca")]
        [CSVColumn("Estimate Calculation")]
        public string ColEstimateCalculation { get; set; }
        
        [Text("Additional Remarks", "en-ca")]
        [Text("Additional Remarks", "fr-ca")]
        [CSVColumn("Additional Remarks")]
        public string ColAdditionalRemarks { get; set; }
    }
}
</code></pre>
</details>

Notice how each property mirrors a column of the CSV. Whenever you wish to do a derived computation, you are free to use any field on that row. For example, if we wanted to derive the a new property which puts together the additional remarks and the source, it would be as simple as adding a new property:

```cs
public string MyNameProperty => $"{ColDataSource} says that {ColAdditionalRemarks}";
```

Derivations such as this are to be done sparingly, as any data derived within the master entity may be stored as a literal inside of the database. The same kinds of derivation are possible within the generated models. If deriving the data is a slow process (i.e. calls an API, does a CPU-intensive computation), deriving it in the master entity will prevent the need to compute it for every request.

We will take advantage of this feature in order to parse our numbers for the numeric values: 

```cs
[CVInterpretation]
public int CVInterpretation => int.Parse(ColCVInterpretation);
[CVValue]
public double? CVValue => double.TryParse(ColCV, out var result) ? result : (double?)null;
[PointAverage]
public double? PointAverage => double.TryParse(ColPercent, out var result) ? result : (double?)null;
[PointUpper]
public double? PointUpper => double.TryParse(ColCIUpper95, out var result) ? result : (double?)null;
[PointLower]
public double? PointLower => double.TryParse(ColCILow95, out var result) ? result : (double?)null;
```