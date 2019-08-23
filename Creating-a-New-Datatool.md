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

# Deriving Data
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

The top section of the file should point to, order derive data using the other available columns. The end result should look similar to this:

```cs
// This file was written by a tool
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Models.Metadata;
using System.ComponentModel.DataAnnotations;

namespace Models.Contexts.CMSIF {
    public class Master {
        
        /*** SNIP ***/

        /** Modify below to resolve to valid data. These can also be adjusted from the generated models if you want them to be derived later **/
        [Title]
        public string Title => null;
        [CVInterpretation]
        public int CVInterpretation => int.Parse(ColCVInterpretation);
        [CVValue]
        public double? CVValue => double.TryParse(ColCV, out var result) ? result : (double?)null;
        [CVRangeUpper]
        public double? CVRangeUpper => null;
        [CVRangeLower]
        public double? CVRangeLower => null;
        [PointAverage]
        public double? PointAverage => double.TryParse(ColPercent, out var result) ? result : (double?)null;
        [PointUpper]
        public double? PointUpper => double.TryParse(ColCIUpper95, out var result) ? result : (double?)null;
        [PointLower]
        public double? PointLower => double.TryParse(ColCILow95, out var result) ? result : (double?)null;
        [UnitShort]
        public string UnitShort => ColLabel;
        [UnitLong]
        public string UnitLong => ColLabel;
        [DataLabelTable]
        public string DataLabelTable => ColDisaggregation;
        [DataLabelChart]
        public string DataLabelChart => ColDisaggregation;
        [Aggregator]
        public bool Aggregator => false;
        [Include]
        public bool Include => true;


        /** Modify below to mark filters with their levels and text to display**/
        /*** SNIP ***/
        
    }
}
```

Bring your attention to the `CVRangeUpper`. The `CVRangeUpper` is not available in the CMSIF dataset as of writing. However, the `?` next to the type means it is Nullable, and therefore okay to omit. Meanwhile, the `Title` points to null as well. This is semantically okay as strings are inherently nullable, but it is not ommittable insofar as the data tool is concerned. The reason we will leave it as null is because we will derive the title in the models later.

# Marking Filters
Each data tool features "filters". They are the dropdowns featured on the left side of the data tool page. You need to indicate what they are within the master entity using the `[Filer(n)]` notation. `[Filter(0)]` is the top level filter, `[Filter(1)]` is the second filter, and so on. The last filter will be used to identify the individual points on the chart. You need have at least 3 in total.

I have marked the filters as follows:

```cs
[Text("Domain", "en-ca")]
[Text("Domain", "fr-ca")]
[CSVColumn("Domain")]
[Filter(0)]
public string ColDomain { get; set; }

[Text("Indicator", "en-ca")]
[Text("Indicator", "fr-ca")]
[CSVColumn("Indicator")]
[Filter(1)]
public string ColIndicator { get; set; }

[Text("Measure", "en-ca")]
[Text("Measure", "fr-ca")]
[CSVColumn("Measures")]
[Filter(2)]
public string ColMeasures { get; set; }

[Text("Data Breakdown", "en-ca")]
[Text("Data Breakdown", "fr-ca")]
[CSVColumn("Data Breakdowns")]
[Filter(3)]
public string ColDataBreakdowns { get; set; }

[Text("Disaggregation", "en-ca")]
[Text("Disaggregation", "fr-ca")]
[CSVColumn("Disaggregation")]
[Filter(4)]
public string ColDisaggregation { get; set; }
```

The text can and should be modified to reflect the desired label for each dropdown for each language.

# Marking Additional Information

There is some additional information you may wish to display in one of two sections, the measure description table or the notes section. This is done using the `[ShowOn(...)]` attribute notation. While this can be done for any number of properties, we will only do it for three for sake of example.

```cs
[Text("Additional Remarks", "en-ca")]
[Text("Additional Remarks", "fr-ca")]
[CSVColumn("Additional Remarks")]
[ShowOn(TextAppearance.Notes)]
public string ColAdditionalRemarks { get; set; }

[Text("Population", "en-ca")]
[Text("Population", "fr-ca")]
[CSVColumn("Population")]
[ShowOn(TextAppearance.MeasureDescription)]
public string ColPopulation { get; set; }

[Text("Data Source", "en-ca")]
[Text("Data Source", "fr-ca")]
[CSVColumn("Data Source")]
[ShowOn(TextAppearance.MeasureDescription | TextAppearance.Notes)] // Displays for both. You probably shouldn't do this, but you can.
public string ColDataSource { get; set; }
```

Once that is completed to your liking, we can move on to generating the models. 

# Working with the Models

Models file will often get generated correctly the first time. Notice the `[BindToMaster(...)]` attribute notation. If a property is annotated with it, it will get its data from the master entity and cannot derive data. If you wish to replace it with derived data, you must remove the annotation. Lets do exactly that for the Title property:

```cs
// Before
[Title]
[Text("en-ca")]
[BindToMaster("Title")]
public string TitleEn { get; set; }
[Title]
[TranslateProperty("TitleEn")]
[Text("en-fr")]
public string TitleFr { get; set; }
// After
[Title]
[Text("en-ca")]
public string TitleEn => $"{ColDataBreakdownsNameEn}, by {UnitLongEn}";
[Title]
[Text("en-fr")]
public string TitleFr => $"{ColDataBreakdownsNameFr}, by {UnitLongFr}";
```

You may have also noticed the `[TranslateProperty(...)]` notation. This notation directs the import tool in retriving the source text to translate in order to compute a property. It should be removed from derived properties. Refer to appropriate documentation for this use-case.

You can further revise all attributes and properties at this phase to your liking without needing to go through the generation process again.

Once satisfied, press enter to continue.

# Data Loading
After the above has been completed, the tool should automatically begin loading the data into the database using the connectionstring you supplied at the start. If the connection fails, use the `--load` argument instead of the `--generate` argument in order to not needlessly go through the generation process again.

# Testing Data Tool
In order to test the data tool, you will need to write some Razor views. Copy-paste the existing sample views folder and rename it in order to match the name of your dataset.