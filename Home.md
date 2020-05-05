## Getting Started
Use the wiki sidebar to find instructions and technical notes for different parts of the user interface. These pages loosely correspond to tdaview's actual menu headings.

## Examples
You can view and download all [example files](https://github.com/WalshKieran/tdaview/tree/master/examples), or edit them directly using the tdaview **examples** drop-down. Furthermore, the tdaview **load** tab contains precalculated mapper objects with the parameters described below. While these simple trials are mostly time-series, this is not a requirement for topological data analysis.

### Falcon Heavy Launch
Rocket data was originally parsed from the 2018 SpaceX stream, sourced with additional analysis from [shahar603](https://github.com/shahar603/Telemetry-Data/tree/master/Falcon%20Heavy%20Demo%201). This matrix is first trivially split into [data](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Falcon%20Heavy%20Rocket%20Launch/falcondata.csv) _(velocity, velocity_x, velocity_y, acceleration)_ and [metadata](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Falcon%20Heavy%20Rocket%20Launch/falconmeta.csv) _(altitude, downrange_distance, angle, stage)_ datasets. A unique key, the _time_ since the launch in seconds, is used to link data columns and metadata rows.

To analyze these 519 entries/seconds, we attempt to use mapper 1D since we anticipate most variables exhibit simple non-increasing or non-decreasing behavior with high correlation. There are two stages and a main engine cut-off so we try interval numbers 3-10 to find a good amount of fidelity for these expected features.


![](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Falcon%20Heavy%20Rocket%20Launch/figure.png)

This produces a single sequence of connected nodes. The above graph is formatted such that node size represents altitude while the pie charts indicate the stages of the contained entries. It is important to note that while these are mostly in sequential order, this is not necessarily the case; for example, similarities may be found between the first stage and second stage burns such that very different time periods end up in the same cluster.

### Climate Change
Climate data from 1983 to 2008 compiled by [Mithilesh Kumar](https://www.kaggle.com/econdata/climate-change). A main feature of this data-set is its inclusion of uncorrelated El Niño as well as various greenhouse gas levels alongside global temperature. Since we want to compare the shading of the graph with El Niño with that of CO2, we only include the time and temperature in the [data](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Climate%20Change/climatedata.csv) file _(Year, Month, Temp)_ to avoid confounding variables. Consequently, the [metadata](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Climate%20Change/climatemeta.csv) file contains all our candidate contributors to global warming _(MEI, CO2, CH4, N2O, CFC.11, CFC.12, TSI, Aerosols)_. Time will again serve as our unique key.

To investigate these 308 entries/months, we first try to use mapper 2D since we expect seasonal as well as annual fluctuations in our temperatures. Since our data covers twenty-five years, this gives 12x25 intervals but because tdaview only supports a single interval count, we will start at 12. Furthermore, we don't expect many features year-to-year other than various variables increasing. One feature could be 2008, often cited in global emissions targets since it saw uncharacteristically high emissions.

![](https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/Climate%20Change/figure.png)

As with all mapper 2D trials, this attempts to produce a lattice. While it is recommended data be separated into different graphs, the above nodes are colored by El Niño and scaled by CO2. By selecting individual clusters, it can be concluded time approximates a top-right to bottom-left diagonal.

### RNA-Seq Differentiation 
<table>
  <tr>
    <td><img height="600" alt="figure a" src="https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/RNAseq%20Neuronal%20Differentiation/figure_a.PNG"></td>
    <td><img height="600" alt="figure a" src="https://raw.githubusercontent.com/WalshKieran/tdaview/master/examples/RNAseq%20Neuronal%20Differentiation/figure_b.PNG"></td>
  </tr>
  <tr>
     <td>Figure a</td>
     <td>Figure b</td>
  </tr>
 </table>