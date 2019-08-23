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

When prompted to continue, do so and wait for the master entity to generate.


