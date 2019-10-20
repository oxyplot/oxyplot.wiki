## v2.0

- Support .NET Core 3.0 for Windows Forms and WPF
- SDK style projects
- Xamarin, UWP etc. moved to separate repositories to simplify the release process of the core OxyPlot packages

## [v3.0](https://github.com/oxyplot/oxyplot/milestone/3)

- Move reporting functionality to separate repository oxyplot-reporting
- Move OpenXML and PdfSharp projects to separate repo
- Move functionality out of OxyPlot core to the oxyplot-contrib repository
- Complete Pdf export in core library (unicode support)
- Minor breaking changes in architecture

## [v4.0](https://github.com/oxyplot/oxyplot/milestone/4)

- Consider more breaking changes on architecture 
  - move view-model/presentation-model responsibility out of `PlotModel`?
  - remove events in `PlotModel`
  - remove WPF "mirror"-classes that can be used in XAML