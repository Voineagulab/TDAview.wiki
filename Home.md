## Getting Started
Use the wiki sidebar to find instructions and technical notes for different parts of the user interface. 

## Examples
In addition to the two examples described in Walsh et al. Bioinformatics 2020 (RNAseq Neuronal Differentiation and RNAseq Prefrontal Cortex) here we describe 2 more example datasets.
You can view and download all four [example datasets](https://github.com/WalshKieran/tdaview/tree/master/examples), or import them directly using the TDAview **examples** drop-down. Furthermore, the TDAview **load** tab contains precalculated mapper objects with the parameters described below. 


### Climate Change
Climate data from 1983 to 2008 compiled by [Mithilesh Kumar](https://www.kaggle.com/econdata/climate-change). A main feature of this data-set is its inclusion of various greenhouse gas levels alongside global temperature. We include in the [data](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Climate%20Change/climatedata.csv) file _(Year, Month, Temp)_, so each data point has two temporal coordinates (Year and Month), as well as a third coordinate (Temp). The [metadata](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Climate%20Change/climatemeta.csv) file contains all our candidate contributors to global warming _(MEI, CO2, CH4, N2O, CFC.11, CFC.12, TSI, Aerosols)_. The data-point IDs are defined by the combination of year and month.

To investigate these 308 data points, we use both Mapper1D and Mapper2D. Since each year has 12 data points we start by using 12 as a number of intervals. Since this is a low-dimensional (3-dimensional) dataset, we will use Euclidean distance as a distance metric. The graphs obtained by both mapper 1D and 2D clearly reflect the CO2 emissions (but not Aerosols). This example shows how Mapper1D and 2D results differ, with MApper 2D being a spatially refined representation of the Mapper1D graph.
![](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Climate%20Change/climate.png)

### Falcon Heavy Launch
Rocket data was originally parsed from the 2018 SpaceX stream, sourced with additional analysis from [shahar603](https://github.com/shahar603/Telemetry-Data/tree/master/Falcon%20Heavy%20Demo%201). This matrix is first trivially split into [data](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Falcon%20Heavy%20Rocket%20Launch/falcondata.csv) _(velocity, velocity_x, velocity_y, acceleration)_ and [metadata](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Falcon%20Heavy%20Rocket%20Launch/falconmeta.csv) _(altitude, downrange_distance, angle, stage)_ datasets. A unique key, the _time_ since the launch in seconds, is used to link data columns and metadata rows.

To analyze these 519 entries/seconds, we attempt to use mapper 1D since we anticipate most variables exhibit simple non-increasing or non-decreasing behavior with high correlation. There are two stages and a main engine cut-off so we try interval numbers 3-10 to find a good amount of fidelity for these expected features.

![](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Falcon%20Heavy%20Rocket%20Launch/falcon.png)

This produces a single sequence of connected nodes. The above graph is formatted such that node size represents altitude while the pie charts indicate the stages of the contained entries. It is important to note that while these are mostly in sequential order, this is not necessarily the case; for example, similarities may be found between the first stage and second stage burns such that very different time periods end up in the same cluster.
