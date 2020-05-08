## Getting Started
Use the wiki sidebar to find instructions and technical notes for different parts of the user interface. 

## Examples
In addition to the two examples described in Walsh et al. Bioinformatics 2020 (RNAseq Neuronal Differentiation, RNAseq Prefrontal Cortex) here we describe 2 more example datasets.
The examples below are purely illustrative for the functionalities of TDAview, while the examples in Walsh et al. Bioinformatics 2020 show biologically relevant results.
#
You can view and download all four [example datasets](https://github.com/WalshKieran/tdaview/tree/master/examples), or import them directly using the TDAview **examples** drop-down. Furthermore, the TDAview **load** tab contains precalculated mapper objects for the RNAseq Neuronal Differentiation and RNAseq Prefrontal Cortex with the parameters described in Walsh et al. 2020. For the Climate Change and Falcon heavy Launch data sets we illustrate varying some of the Mapper parameters. 
# 
### Climate Change
Climate data from 1983 to 2008 compiled by [Mithilesh Kumar](https://www.kaggle.com/econdata/climate-change). A main feature of this data-set is its inclusion of various greenhouse gas levels alongside global temperature. We include in the [data](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Climate%20Change/climatedata.csv) file _(Year, Month, Temp)_, so each data point has two temporal coordinates (Year and Month), as well as a third coordinate (Temp). The [metadata](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Climate%20Change/climatemeta.csv) file contains all our candidate contributors to global warming _(MEI, CO2, CH4, N2O, CFC.11, CFC.12, TSI, Aerosols)_. The data-point IDs are defined by the combination of year and month.

To investigate these 308 data points, we use both Mapper1D and Mapper2D. Since each year has 12 data points we start by using 12 as a number of intervals. Since this is a low-dimensional (3-dimensional) dataset, we will use Euclidean distance as a distance metric. The graphs obtained by both mapper 1D and 2D clearly reflect the CO2 emissions (but not Aerosols). This example shows how Mapper1D and 2D results differ, with MApper 2D being a spatially refined representation of the Mapper1D graph.
![](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Climate%20Change/climate.png)

### Falcon Heavy Launch
Rocket data was originally parsed from the 2018 SpaceX stream, sourced with additional analysis from [shahar603](https://github.com/shahar603/Telemetry-Data/tree/master/Falcon%20Heavy%20Demo%201) and includes data for 519 time-points, 1s apart. We use as [data](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Falcon%20Heavy%20Rocket%20Launch/falcondata.csv) 
 velocity and acceleration measurements_(velocity, velocity_x, velocity_y, acceleration)_ three and investigate how the temporal variation of velocity and acceleration relate to [metadata](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Falcon%20Heavy%20Rocket%20Launch/falconmeta.csv)variables:_(altitude, downrange_distance, angle, stage)_ datasets. Data-point IDs are defined as the _time_ since the launch in seconds.
We use this 4-dimensional dataset of 519 data-points to illustrate how the choice of parameters influences the Mapper1D graph. The Mapper1D graph captures the temporal variation of velocity and acceleration with altitude. This result is robust to the choice of number of intervals (10,25 or 50), with the only difference being the number of nodes in the graph and the number of data points within each node. 
![](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Falcon%20Heavy%20Rocket%20Launch/falcon.png)