# Grafana Documentation

-   

[Overview](#GrafanaDocumentation-external-Overview)

[Basic Concepts](#GrafanaDocumentation-external-BasicConcepts)

-   [Data Source](#GrafanaDocumentation-external-DataSource)
-   [Organization](#GrafanaDocumentation-external-Organization)
-   [User](#GrafanaDocumentation-external-User)
-   [Row](#GrafanaDocumentation-external-Row)
-   [Panel](#GrafanaDocumentation-external-Panel)
-   [Dashboard](#GrafanaDocumentation-external-Dashboard)

[Getting started](#GrafanaDocumentation-external-Gettingstarted)

-   [Top header](#GrafanaDocumentation-external-Topheader)
-   [Dashboards, Panels, Rows, the building blocks of
    Grafana…](#GrafanaDocumentation-external-Dashboards,Panels,Rows,thebuildingblocksofGrafana…)
-   [Adding & Editing Graphs and
    Panels](#GrafanaDocumentation-external-Adding&EditingGraphsandPanels)
-   [Tips and
    shortcuts](#GrafanaDocumentation-external-Tipsandshortcuts)

[Graph Panel](#GrafanaDocumentation-external-GraphPanel)

-   [General](#GrafanaDocumentation-external-General)
-   [Axes](#GrafanaDocumentation-external-Axes)
-   [X-Axis Mode](#GrafanaDocumentation-external-X-AxisMode)

[Singlestat Panel](#GrafanaDocumentation-external-SinglestatPanel)

-   [Singlestat Panel
    Configuration](#GrafanaDocumentation-external-SinglestatPanelConfiguration)
-   [Coloring](#GrafanaDocumentation-external-Coloring)
-   [Spark Lines](#GrafanaDocumentation-external-SparkLines)
-   [Gauge](#GrafanaDocumentation-external-Gauge)
-   [Value to text
    mapping](#GrafanaDocumentation-external-Valuetotextmapping)
-   [Troubleshooting Multiple Series
    Error](#GrafanaDocumentation-external-TroubleshootingMultipleSeriesError)

[Dashboard Features](#GrafanaDocumentation-external-DashboardFeatures)

-   [Templating](#GrafanaDocumentation-external-Templating)
    -   [What is a
        variable?](#GrafanaDocumentation-external-Whatisavariable?)
    -   [Interpolation](#GrafanaDocumentation-external-Interpolation)
    -   [Variable
        options](#GrafanaDocumentation-external-Variableoptions)
    -   [Adding a
        variable](#GrafanaDocumentation-external-Addingavariable)
-   -   [Basic variable
        options](#GrafanaDocumentation-external-Basicvariableoptions)
    -   [Variable types](#GrafanaDocumentation-external-Variabletypes)
    -   [Query options](#GrafanaDocumentation-external-Queryoptions)
    -   [Query expressions
        (Prometheus)](#GrafanaDocumentation-external-Queryexpressions(Prometheus))
        -   [Query
            variable](#GrafanaDocumentation-external-Queryvariable)
        -   [Using variables in
            queries](#GrafanaDocumentation-external-Usingvariablesinqueries)
    -   [Selection
        Options](#GrafanaDocumentation-external-SelectionOptions)
    -   [Repeating
        Panels](#GrafanaDocumentation-external-RepeatingPanels)

-   [Export & Import](#GrafanaDocumentation-external-Export&Import)
-   [Exporting a
    dashboard](#GrafanaDocumentation-external-Exportingadashboard)
-   [Making a dashboard
    portable](#GrafanaDocumentation-external-Makingadashboardportable)
-   [Importing a
    dashboard](#GrafanaDocumentation-external-Importingadashboard)

[Datasource](#GrafanaDocumentation-external-Datasource)

-   [Adding the Prometheus data source to
    Grafana](#GrafanaDocumentation-external-AddingthePrometheusdatasourcetoGrafana)
-   [Data source
    options](#GrafanaDocumentation-external-Datasourceoptions)

<a id="GrafanaDocumentation-external-Overview"></a>

# Overview

Grafana is an open source metric analytics & visualization suite. It is
most commonly used for visualizing time series data for infrastructure
and application analytics

but many use it in other domains including industrial sensors, home
automation, weather, and process control.

Majority of the information on this page is being pulled from
[Grafana](http://docs.grafana.org/)website.

<a id="GrafanaDocumentation-external-BasicConcepts"></a>

# Basic Concepts

<a id="GrafanaDocumentation-external-DataSource"></a>

## Data Source

Grafana supports many different storage backends for your time series
data (Data Source). Each Data Source has a specific Query Editor that is
customized for the features and capabilities that the particular Data
Source exposes.

The following datasources are officially supported: Graphite, InfluxDB,
OpenTSDB, Prometheus, Elasticsearch, CloudWatch.

The query language and capabilities of each Data Source are obviously
very different. You can combine data from multiple Data Sources onto a
single Dashboard, but each Panel is tied to a specific Data Source that
belongs to a particular Organization.

<a id="GrafanaDocumentation-external-Organization"></a>

## Organization

Grafana supports multiple organizations in order to support a wide
variety of deployment models, including using a single Grafana instance
to provide service to multiple potentially untrusted Organizations.

In many cases, Grafana will be deployed with a single Organization.

Each Organization can have one or more Data Sources.

All Dashboards are owned by a particular Organization.

<a id="GrafanaDocumentation-external-User"></a>

## User

A User is a named account in Grafana. A user can belong to one or more
Organizations, and can be assigned different levels of privileges
through roles.

Grafana supports a wide variety of internal and external ways for Users
to authenticate themselves. These include from its own integrated
database, from an external SQL server, or from an external LDAP server.

For more details please refer to User Auth

<a id="GrafanaDocumentation-external-Row"></a>

## Row

A Row is a logical divider within a Dashboard, and is used to group
Panels together.

Rows are always 12 “units” wide. These units are automatically scaled
dependent on the horizontal resolution of your browser. You can control
the relative width of Panels within a row by setting their own width.

We utilize a unit abstraction so that Grafana looks great on all screens
both small and huge.

<a id="GrafanaDocumentation-external-Panel"></a>

## Panel

The Panel is the basic visualization building block in Grafana. Each
Panel provides a Query Editor (dependent on the Data Source selected in
the panel) that allows you to extract the perfect visualization to
display on the Panel by utilizing the Query Editor

There are a wide variety of styling and formatting options that each
Panel exposes to allow you to create the perfect picture.

Panels can be dragged and dropped and rearranged on the Dashboard. They
can also be resized.

There are currently four Panel types: Graph, Singlestat, Dashlist,
Table,and Text.

Panels like the Graph panel allow you to graph as many metrics and
series as you want. Other panels like Singlestat require a reduction of
a single query into a single number. Dashlist and Text are special
panels that do not connect to any Data Source.

Panels can be made more dynamic by utilizing Dashboard Templating
variable strings within the panel configuration (including queries to
your Data Source configured via the Query Editor).

Utilize the Repeating Panel functionality to dynamically create or
remove Panels based on the Templating Variables selected.

The time range on Panels is normally what is set in the Dashboard time
picker but this can be overridden by utilizes Panel specific time
overrides.

Panels (or an entire Dashboard) can be Shared easily in a variety of
ways. You can send a link to someone who has a login to your Grafana.
You can use the Snapshot feature to encode all the data currently being
viewed into a static and interactive

JSON document; it’s so much better than emailing a screenshot!

<a id="GrafanaDocumentation-external-Dashboard"></a>

## Dashboard

The Dashboard is where it all comes together. Dashboards can be thought
of as of a set of one or more Panels organized and arranged into one or
more Rows.

The time period for the Dashboard can be controlled by the Dashboard
time picker in the upper right of the Dashboard.

Dashboards can utilize Templating to make them more dynamic and
interactive.

Dashboards can utilize Annotations to display event data across Panels.
This can help correlate the time series data in the Panel with other
events.

Dashboards (or a specific Panel) can be Shared easily in a variety of
ways. You can send a link to someone who has a login to your Grafana.
You can use the
[Snapshot](http://docs.grafana.org/reference/sharing/#snapshots) feature
to encode all the data currently being viewed into a static and
interactive

JSON document; it’s so much better than emailing a screenshot!

Dashboards can be tagged, and the Dashboard picker provides quick,
searchable access to all Dashboards in a particular Organization.

<a id="GrafanaDocumentation-external-Gettingstarted"></a>

# Getting started

<a id="GrafanaDocumentation-external-Topheader"></a>

## Top header

![](attachments/806428444/806428415.png)

The image above shows you the top header for a Dashboard.

1.  Side menubar toggle: This toggles the side menu, allowing you to
    focus on the data presented in the dashboard. The side menu provides
    access to features unrelated to a Dashboard such as Users,
    Organizations, and Data Sources.
2.  Dashboard dropdown: This dropdown shows you which Dashboard you are
    currently viewing, and allows you to easily switch to a new
    Dashboard. From here you can also create a new Dashboard, Import
    existing Dashboards, and manage Dashboard playlists.
3.  Star Dashboard: Star (or unstar) the current Dashboard. Starred
    Dashboards will show up on your own Home Dashboard by default, and
    are a convenient way to mark Dashboards that you’re interested in.
4.  Share Dashboard: Share the current dashboard by creating a link or
    create a static Snapshot of it. Make sure the Dashboard is saved
    before sharing.
5.  Save dashboard: The current Dashboard will be saved with the current
    Dashboard name.
6.  Settings: Manage Dashboard settings and features such as Templating
    and Annotations.

<a id="GrafanaDocumentation-external-Dashboards,Panels,Rows,thebuildingblocksofGrafana…"></a>

## Dashboards, Panels, Rows, the building blocks of Grafana…

Dashboards are at the core of what Grafana is all about. Dashboards are
composed of individual Panels arranged on a number of Rows. Grafana
ships with a variety of Panels. Grafana makes it easy to construct the
right queries,

and customize the display properties so that you can create the perfect
Dashboard for your need. Each Panel can interact with data from any
configured Grafana Data Source (currently InfluxDB, Graphite, OpenTSDB,
Prometheus and Cloudwatch).

The Basic Concepts guide explores these key ideas in detail.

![](attachments/806428444/806428417.png)

1.  Zoom out time range
2.  Time picker dropdown. Here you can access relative time range
    options, auto refresh options and set custom absolute time ranges.
3.  Manual refresh button. Will cause all panels to refresh (fetch new
    data).
4.  Row controls menu. Via this menu you can add panels to the row, set
    row height and more.
5.  Dashboard panel. You edit panels by clicking the panel title.
6.  Graph legend. You can change series colors, y-axis and series
    visibility directly from the legend.

<a id="GrafanaDocumentation-external-Adding&amp;EditingGraphsandPanels"></a>

## Adding & Editing Graphs and Panels

![](attachments/806428444/806428418.png)

![](attachments/806428444/806428419.png)

1.  You add panels via row menu. The row menu is the icon to the left of
    each row.
2.  To edit the graph you click on the graph title to open the panel
    menu, then `Edit`.
3.  This should take you to the `Metrics` tab. In this tab you should
    see the editor for your default data source.

When you click the `Metrics` tab, you are presented with a Query Editor
that is specific to the Panel Data Source. Use the Query Editor to build
your queries and Grafana will visualize them in real time.

<a id="GrafanaDocumentation-external-Tipsandshortcuts"></a>

## Tips and shortcuts

-   Click the graph title and in the dropdown menu quickly change span
    or duplicate the panel.
-   Click the Save icon in the menu to save the dashboard with a new
    name
-   Click the Save icon in the menu and then advanced to export the
    dashboard to json file, or set it as your default dashboard.
-   Click the colored icon in the legend to select series color
-   Click series name in the legend to hide series
-   Ctrl/Shift/Meta + Click legend name to hide other series

<a id="GrafanaDocumentation-external-GraphPanel"></a>

# Graph Panel

The main panel in Grafana is simply named Graph. It provides a very rich
set of graphing options.

![](attachments/806428444/806428420.png)

![](http://docs.grafana.org/assets/img/zoom.png)

1.  Clicking the title for a panel exposes a menu. The `edit` option
    opens additional configuration options for the panel.
2.  Click to open color & axis selection.
3.  Click to only show this series. Shift/Ctrl + click to hide series.

<a id="GrafanaDocumentation-external-General"></a>

## General

![](attachments/806428444/806428421.png)

-   `Title` - The panel title on the dashboard
-   `Span` - The panel width in columns
-   `Height` - The panel contents height in pixels

<a id="GrafanaDocumentation-external-Axes"></a>

## Axes

![](attachments/806428444/806428422.png)

The Axes tab controls the display of axes, grids and legend. The
`Left Y` and `Right Y` can be customized using:

-   `Unit` - The display unit for the Y value
-   `Grid Max` - The maximum Y value. (default auto)
-   `Grid Min` - The minimum Y value. (default auto)
-   `Label` - The Y axis label (default “”)

Axes can also be hidden by unchecking the appropriate box from
`Show Axis`.

<a id="GrafanaDocumentation-external-X-AxisMode"></a>

## X-Axis Mode

There are three options:

-   The default option is `Time` and means the x-axis represents time
    and that the data is grouped by time (for example, by hour or by
    minute).

-   The `Series` option means that the data is grouped by series and not
    by time. The y-axis still represents the value.

![](attachments/806428444/806428423.png)

The `Histogram` option converts the graph into a histogram. A Histogram
is a kind of bar chart that groups numbers into ranges, often called
buckets or bins. Taller bars show that more data falls in that range.

Histograms and buckets are described in more detail here.

![](attachments/806428444/806428424.png)

<a id="GrafanaDocumentation-external-SinglestatPanel"></a>

# Singlestat Panel

![](attachments/806428444/806428425.png)

The Singlestat Panel allows you to show the one main summary stat of a
SINGLE series. It reduces the series into a single number (by looking at
the max, min, average, or sum of values in the series). Singlestat

also provides thresholds to color the stat or the Panel background. It
can also translate the single number into a text value, and show a
sparkline summary of the series.

<a id="GrafanaDocumentation-external-SinglestatPanelConfiguration"></a>

## Singlestat Panel Configuration

The singlestat panel has a normal query editor to allow you define your
exact metric queries like many other Panels. Through the Options tab,
you can access the Singlestat-specific functionality.

![](attachments/806428444/806428426.png)

1.  `Stats`: The Stats field let you set the function (min, max,
    average, current, total, first, delta, range) that your entire query
    is reduced into a single value with. This reduces the entire query
    into a single summary value that is displayed.
    -   `min` - The smallest value in the series
    -   `max` - The largest value in the series
    -   `avg` - The average of all the non-null values in the series
    -   `current` - The last value in the series. If the series ends on
        null the previous value will be used.
    -   `total` - The sum of all the non-null values in the series
    -   `first` - The first value in the series
    -   `delta` - The total incremental increase (of a counter) in the
        series. An attempt is made to account for counter resets, but
        this will only be accurate for single instance metrics. Used to
        show total counter increase in time series.
    -   `diff` - The difference betwen ‘current’ (last value) and
        ‘first’.
    -   `range` - The difference between ‘min’ and ‘max’. Useful the
        show the range of change for a gauge.
2.  `Prefix/Postfix`: The Prefix/Postfix fields let you define a custom
    label to appear *before/after* the value. The `$__name` variable can
    be used here to use the series name or alias from the metric query.
3.  `Units`: Units are appended to the the Singlestat within the panel,
    and will respect the color and threshold settings for the value.
4.  `Decimals`: The Decimal field allows you to override the automatic
    decimal precision, and set it explicitly.
5.  `Font Size`: You can use this section to select the font size of the
    different texts in the Singlestat Panel, i.e. prefix, value and
    postfix.

<a id="GrafanaDocumentation-external-Coloring"></a>

## Coloring

The coloring options of the Singlestat Panel config allow you to
dynamically change the colors based on the Singlestat value.

![](attachments/806428444/806428427.png)

1.  `Background`: This checkbox applies the configured thresholds and
    colors to the entirety of the Singlestat Panel background.
2.  `Thresholds`: Change the background and value colors dynamically
    within the panel, depending on the Singlestat value. The threshold
    field accepts **2 comma-separated** values which represent 3 ranges
    that  
    correspond to the three colors directly to the right. For example:
    if the thresholds are 70, 90 then the first color represents &lt;
    70, the second color represents between 70 and 90 and the third
    color represents &gt; 90.
3.  `Colors`: Select a color and opacity
4.  `Value`: This checkbox applies the configured thresholds and colors
    to the summary stat.
5.  `Invert order`: This link toggles the threshold color order.  
    For example: Green, Orange, Red will become Red, Orange, Green
    (![](attachments/806428444/806428428.png))

<a id="GrafanaDocumentation-external-SparkLines"></a>

## Spark Lines

Sparklines are a great way of seeing the historical data related to the
summary stat, providing valuable context at a glance. Sparklines act
differently than traditional Graph Panels and do not include x or y
axis, coordinates, a legend, or ability to interact with the graph.

![](attachments/806428444/806428429.png)

1.  `Show`: The show checkbox will toggle whether the spark line is
    shown in the Panel. When unselected, only the Singlestat value will
    appear.
2.  `Full Height`: Check if you want the sparklines to take up the full
    panel height, or uncheck if they should be below the main Singlestat
    value.
3.  `Line Color`: This color selection applies to the color of the
    sparkline itself.
4.  `Fill Color`: This color selection applies to the area below the
    sparkline.

<a id="GrafanaDocumentation-external-Gauge"></a>

## Gauge

Gauges gives a clear picture of how high a value is in it’s context.
It’s a great way to see if a value is close to the thresholds. The gauge
uses the colors set in the color options.

![](attachments/806428444/806428430.png)

1.  `Show`: The show checkbox will toggle wether the gauge is shown in
    the panel. When unselected, only the Singlestat value will appear.
2.  `Min/Max`: This sets the start and end point for the gauge.
3.  `Threshold Labels`: Check if you want to show the threshold labels.
    Thresholds are set in the color options.
4.  `Threshold Markers`: Check if you want to have a second meter
    showing the thresholds.

<a id="GrafanaDocumentation-external-Valuetotextmapping"></a>

## Value to text mapping

Value to text mapping allows you to translate the value of the summary
stat into explicit text. The text will respect all styling, thresholds
and customization defined for the value. This can be useful to translate
the

number of the main Singlestat value into a context-specific
human-readable word or message.

![](attachments/806428444/806428431.png)

<a id="GrafanaDocumentation-external-TroubleshootingMultipleSeriesError"></a>

## Troubleshooting Multiple Series Error

![](attachments/806428444/806428432.png)

Grafana 2.5 introduced stricter checking for multiple-series on
singlestat panels. In previous versions, the panel logic did not verify
that only a single series was used, and instead, displayed the first
series

encountered. Depending on your data source, this could have lead to
inconsistent data being shown and/or a general confusion about which
metric was being displayed.

To fix your singlestat panel:

-   Edit your panel by clicking the Panel Title and selecting *Edit*.

-   Do you have multiple queries in the metrics tab?

    -   Solution: Select a single query to visualize. You can toggle
        whether a query is visualized by clicking the eye icon on each
        line. If the error persists, continue to the next solution.

-   Do you have one query?

    -   Solution: This likely means your query is returning multiple
        series. You will want to reduce this down to a single series.
        This can be accomplished in many ways, depending on your data
        source.  
        Some common practices include summing the series, averaging or
        any number of other functions. Consult the documentation for
        your data source for additional information.

<a id="GrafanaDocumentation-external-DashboardFeatures"></a>

# Dashboard Features

<a id="GrafanaDocumentation-external-Templating"></a>

## Templating

Templating allows for more interactive and dynamic dashboards. Instead
of hard-coding things like server, application and sensor name in you
metric queries you can use variables in their place. Variables are shown
as

dropdown select boxes at the top of the dashboard. These dropdowns make
it easy to change the data being displayed in your dashboard.

![](attachments/806428444/806428433.png)

<a id="GrafanaDocumentation-external-Whatisavariable?"></a>

### What is a variable?

A variable is a placeholder for a value. You can use variables in metric
queries and in panel titles. So when you change the value, using the
dropdown at the top of the dashboard, your panel’s metric queries will
change to reflect the new value.

<a id="GrafanaDocumentation-external-Interpolation"></a>

### Interpolation

Panel titles and metric queries can refer to variables using two
different syntaxes:

-   `$<varname>` Example: apps.frontend.$server.requests.count
-   `[[varname]]` Example: apps.frontend.\[\[server\]\].requests.count

Why two ways? The first syntax is easier to read and write but does not
allow you to use a variable in the middle of word. Use the second syntax
in expressions like `my.server[[serverNumber]].count`.

Before queries are sent to your data source the query is
**interpolated**, meaning the variable is replaced with its current
value. During interpolation the variable value might be **escaped** in
order to conform to the syntax of the query language and where

it is used. For example, a variable used in a regex expression in an
InfluxDB or Prometheus query will be regex escaped. Read the data source
specific documentation article for details on value escaping during
interpolation.

<a id="GrafanaDocumentation-external-Variableoptions"></a>

### Variable options

A variable is presented as a dropdown select box at the top of the
dashboard. It has a current value and a set of **options**. The
**options** is the set of values you can choose from.

<a id="GrafanaDocumentation-external-Addingavariable"></a>

### Adding a variable

You add variables via Dashboard cogs menu &gt; Templating. This opens up
a list of variables and a `New` button to create a new variable.

<a id="GrafanaDocumentation-external-Basicvariableoptions"></a>

### Basic variable options

![](attachments/806428444/806428435.png)

<a id="GrafanaDocumentation-external-Variabletypes"></a>

### Variable types

![](attachments/806428444/806428436.png)

<a id="GrafanaDocumentation-external-Queryoptions"></a>

### Query options

This variable type is the most powerful and complex as it can
dynamically fetch its options using a data source query.

![](attachments/806428444/806428437.png)

<a id="GrafanaDocumentation-external-Queryexpressions(Prometheus)"></a>

### Query expressions (Prometheus)

<a id="GrafanaDocumentation-external-Queryvariable"></a>

#### Query variable

Variable of the type *Query* allows you to query Prometheus for a list
of metrics, labels or label values. The Prometheus data source plugin
provides the following functions you can use in the `Query` input field.

![](attachments/806428444/806428438.png)

<a id="GrafanaDocumentation-external-Usingvariablesinqueries"></a>

#### Using variables in queries

There are two syntaxes:

-   `$<varname>` Example: rate(http\_requests\_total{job=~“$job”}\[5m\])
-   `[[varname]]` Example:
    rate(http\_requests\_total{job=~”\[\[job\]\]“}\[5m\])

Why two ways? The first syntax is easier to read and write but does not
allow you to use a variable in the middle of a word. When the
*Multi-value* or *Include all value* options are enabled, Grafana
converts the

labels from plain text to a regex compatible string. Which means you
have to use `=~` instead of `=`.

<a id="GrafanaDocumentation-external-SelectionOptions"></a>

### Selection Options

![](attachments/806428444/806428439.png)

<a id="GrafanaDocumentation-external-RepeatingPanels"></a>

### Repeating Panels

Template variables can be very useful to dynamically change your queries
across a whole dashboard. If you want Grafana to dynamically create new
panels or rows based on what values you have selected you can use the
*Repeat* feature.

If you have a variable with `Multi-value` or `Include all value` options
enabled you can choose one panel or one row and have Grafana repeat that
row for every selected value. You find this option under the General tab
in panel edit mode.

Select the variable to repeat by, and a `min span`. The `min span`
controls how small Grafana will make the panels (if you have many values
selected). Grafana will automatically adjust the width of each repeated
panel so that the whole row is filled.

Currently, you cannot mix other panels on a row with a repeated panel.

Only make changes to the first panel (the original template). To have
the changes take effect on all panels you need to trigger a dynamic
dashboard re-build. You can do this by either changing the variable
value (that is the basis for the repeat) or reload the dashboard.

<a id="GrafanaDocumentation-external-Export&amp;Import"></a>

## Export & Import

Grafana Dashboards can easily be exported and imported, either from the
UI or from the HTTP API.

<a id="GrafanaDocumentation-external-Exportingadashboard"></a>

## Exporting a dashboard

Dashboards are exported in Grafana JSON format, and contain everything
you need (layout, variables, styles, data sources, queries, etc)to
import the dashboard at a later time.

The export feature is accessed from the share menu.

![](attachments/806428444/806428440.png)

<a id="GrafanaDocumentation-external-Makingadashboardportable"></a>

## Making a dashboard portable

If you want to export a dashboard for others to use then it could be a
good idea to add template variables for things like a metric prefix (use
constant variable) and server name.

A template variable of the type `Constant` will automatically be hidden
in the dashboard, and will also be added as an required input when the
dashboard is imported.

<a id="GrafanaDocumentation-external-Importingadashboard"></a>

## Importing a dashboard

To import a dashboard open dashboard search and then hit the import
button.

![](attachments/806428444/806428441.png)

From here you can upload a dashboard json file, paste a
[Grafana.com](http://Grafana.com) dashboard url or paste dashboard json
text directly into the text area.

![](attachments/806428444/806428442.png)

In step 2 of the import process Grafana will let you change the name of
the dashboard, pick what data source you want the dashboard to use and
specify any metric prefixes (if the dashboard use any).

<a id="GrafanaDocumentation-external-Datasource"></a>

# Datasource

Grafana includes built-in support for Prometheus.

<a id="GrafanaDocumentation-external-AddingthePrometheusdatasourcetoGrafana"></a>

## Adding the Prometheus data source to Grafana

1.  Open the side menu by clicking the Grafana icon in the top header.
2.  In the side menu under the `Dashboards` link you should find a link
    named `Data Sources`.
3.  Click the `+ Add data source` button in the top header.
4.  Select `Prometheus` from the *Type* dropdown.

<a id="GrafanaDocumentation-external-Datasourceoptions"></a>

## Data source options

![](attachments/806428444/806428443.png)

## Attachments:

![](images/icons/bullet_blue.gif) [image2017-9-26
10:39:50.png](attachments/806428444/806428415.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:40:44.png](attachments/806428444/806428417.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
11:11:19.png](attachments/806428444/806428418.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
11:12:21.png](attachments/806428444/806428419.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:42:35.png](attachments/806428444/806428420.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:44:25.png](attachments/806428444/806428421.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:45:44.png](attachments/806428444/806428422.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:47:9.png](attachments/806428444/806428423.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:47:50.png](attachments/806428444/806428424.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:49:21.png](attachments/806428444/806428425.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:50:14.png](attachments/806428444/806428426.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:51:9.png](attachments/806428444/806428427.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:51:46.png](attachments/806428444/806428428.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:52:38.png](attachments/806428444/806428429.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:53:15.png](attachments/806428444/806428430.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:54:21.png](attachments/806428444/806428431.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:55:1.png](attachments/806428444/806428432.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:55:56.png](attachments/806428444/806428433.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:57:35.png](attachments/806428444/806428434.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:58:10.png](attachments/806428444/806428435.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:58:38.png](attachments/806428444/806428436.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
10:59:38.png](attachments/806428444/806428437.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
11:1:7.png](attachments/806428444/806428438.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
11:2:43.png](attachments/806428444/806428439.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
11:6:20.png](attachments/806428444/806428440.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
11:7:18.png](attachments/806428444/806428441.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
11:7:48.png](attachments/806428444/806428442.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-26
11:9:41.png](attachments/806428444/806428443.png) (image/png)  
