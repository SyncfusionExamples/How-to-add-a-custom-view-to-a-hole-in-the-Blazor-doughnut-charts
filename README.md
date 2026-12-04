# How to Add a Custom View Inside a Blazor Doughnut Chart Hole

## Overview

This sample demonstrates how to display custom HTML content inside the center hole of a Syncfusion [Blazor Chart](https://www.syncfusion.com/blazor-components/blazor-charts) doughnut chart. The implementation uses an accumulation chart configured as a doughnut chart and places an annotation within the series region to render custom UI content in the chart center.

By using chart annotations, developers can enrich doughnut charts with images, icons, KPI indicators, navigation controls, or other custom elements. This approach allows important contextual information to be displayed prominently without affecting the chart's underlying data visualization.

## Features

- **Custom Doughnut center content** - Demonstrates how to display custom content within the hollow center of a Doughnut Chart.
- **Center view customization** - Adds text, images, icons, or other visual elements to enhance the chart's presentation.
- **Rich data visualization** - Combines chart data with contextual information to provide a more meaningful user experience.
- **Dynamic content display** - Supports updating the center content based on application data or user interactions.
- **Improved information visibility** - Highlights key metrics, totals, percentages, or summary values directly within the chart.
- **Custom template integration** - Demonstrates how to render personalized UI elements inside the doughnut hole area.
- **Enhanced dashboard design** - Creates visually appealing dashboards by utilizing the otherwise unused center space.
- **Interactive user experience** - Combines custom center content with chart features such as tooltips, legends, and data labels.
- **Syncfusion Doughnut Chart integration** - Showcases customization capabilities available in the Syncfusion Blazor Doughnut Chart component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`DoughnutView.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `DoughnutView.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code example

**Home.razor**

```cshtml

@using Syncfusion.Blazor.Charts

<SfAccumulationChart Title="Mobile Browser Statistics">

    <AccumulationChartSeriesCollection>
        <AccumulationChartSeries DataSource="@StatisticsDetails" XName="Browser" YName="Users" Name="Browser" InnerRadius="40%" Radius="200">
        </AccumulationChartSeries>
    </AccumulationChartSeriesCollection>

    <AccumulationChartLegendSettings Visible="false"></AccumulationChartLegendSettings>

    <AccumulationChartAnnotations>
        <AccumulationChartAnnotation Region="Regions.Series" X="43%" Y="43%">
            <ContentTemplate>
                <div id="back" style="visibility:visible; cursor:pointer;padding:3px;width:30px; height:30px;">                     
                    <img src="https://i.pinimg.com/564x/9a/31/96/9a31966df8f450c8df5435c8a064274f.jpg" alt="Girl in a jacket" width="80" height="80">
                </div>
            </ContentTemplate>
        </AccumulationChartAnnotation>
    </AccumulationChartAnnotations>

</SfAccumulationChart>
 
@code {

    public class Statistics
    {
        public string Browser { get; set; }
        public double Users { get; set; }
    }

    public List<Statistics> StatisticsDetails = new List<Statistics>
    {
        new Statistics { Browser = "Chrome", Users = 37 },
        new Statistics { Browser = "UC Browser", Users = 17 },
        new Statistics { Browser = "iPhone", Users = 19 },
        new Statistics { Browser = "Others", Users = 4  },
        new Statistics { Browser = "Opera", Users = 11 },
        new Statistics { Browser = "Android", Users = 12 },
    };
}
```


The following screenshot illustrates the output of the above code snippet.

**Output:**

![](/custom-view-in-doughnut-hole.png) 
 
## Conclusion

We hope you enjoyed learning how to add a custom view inside the hole of a doughnut chart using the Blazor Chart Component.

You can refer to our [Blazor Chart feature tour](https://www.syncfusion.com/blazor-components/blazor-charts) page to know about its other groundbreaking feature representations and [documentation](https://help.syncfusion.com/chart-sdk/blazor/charts/getting-started), and how to quickly get started for configuration specifications. You can also explore our [Blazor Chart example](https://blazor.syncfusion.com/demos/chart/line?theme=fluent2) to understand how to create and manipulate data.

For current customers, you can check out our components from the [License and Downloads](https://www.syncfusion.com/sales/teamlicense) page. If you are new to Syncfusion, you can try our 30-day [free trial](https://www.syncfusion.com/downloads/blazor) to check out our other controls.

If you have any queries or require clarifications, please let us know in the comments section below. You can also contact us through our [support forums](https://www.syncfusion.com/forums), [support portal](https://support.syncfusion.com/create), or [feedback portal](https://www.syncfusion.com/feedback/blazor-components?control=charts). We are always happy to assist you!