# aspnetcore-doc-to-pdf-esignature-workflow

## Summary

The sample is a single ASP.NET Core (.NET 8) MVC application in [ASP-NET-Core-PDF-Viewer](ASP-NET-Core-PDF-Viewer/). It lets a user:

- Download a sample Word template converted to PDF.
- Upload a `.doc` or `.docx` file, convert it to PDF on the server, and view the result in the Syncfusion PDF Viewer.
- Add a hand-drawn signature annotation to the displayed PDF.

## Changes

Repository layout:

| Path | Purpose |
| --- | --- |
| [ASP-NET-Core-PDF-Viewer/Controllers/HomeController.cs](ASP-NET-Core-PDF-Viewer/Controllers/HomeController.cs) | `ConvertWordtoPDF` returns the bundled template as PDF. `ConvertUploadedWordToPDF` converts an uploaded Word file. Both use Syncfusion `WordDocument` and `DocIORenderer`. |
| [ASP-NET-Core-PDF-Viewer/Views/Home/Index.cshtml](ASP-NET-Core-PDF-Viewer/Views/Home/Index.cshtml) | Hosts the `ejs-pdfviewer` control, an "Open DOCX" toolbar button, a conversion spinner, and a signature annotation added on document load. |
| [ASP-NET-Core-PDF-Viewer/Data/](ASP-NET-Core-PDF-Viewer/Data/) | Sample templates (`Template.doc`, `Template.docx`) used by the download endpoint. |
| [ASP-NET-Core-PDF-Viewer/Program.cs](ASP-NET-Core-PDF-Viewer/Program.cs) | MVC pipeline setup. Serves the app under the `/aspnetcore-doc-to-pdf-esignature-workflow` path base. |
| [ASP-NET-Core-PDF-Viewer/appsettings.json](ASP-NET-Core-PDF-Viewer/appsettings.json) | Logging, `AllowedHosts`, and the `PathBase` setting. |

Key packages (see [Convert-Word-Document-to-PDF.csproj](ASP-NET-Core-PDF-Viewer/Convert-Word-Document-to-PDF.csproj)):

- `Syncfusion.DocIORenderer.Net.Core` 35.2.17
- `Syncfusion.EJ2.AspNet.Core` 35.2.17

## How to run the sample

1. Install the .NET 8 SDK.
2. Go to the `ASP-NET-Core-PDF-Viewer` folder and run:

   ```bash
   dotnet run
   ```

3. Open the URL printed in the console. The app is served under the `/aspnetcore-doc-to-pdf-esignature-workflow` path base.

## Related documentation

- [Signature annotation in the ASP.NET Core PDF Viewer](https://help.syncfusion.com/document-processing/pdf/pdf-viewer/asp-net-core/annotation/signature-annotation): explains how to add and configure signature annotations in the PDF Viewer. The sample uses this in `Index.cshtml` to add a signature to page 1 when the document loads.
- [Convert Word documents to PDF in ASP.NET Core](https://help.syncfusion.com/document-processing/word/conversions/word-to-pdf/net/convert-word-document-to-pdf-in-asp-net-core): explains how to convert Word files to PDF with the DocIO and DocIORenderer libraries. The sample uses this in `HomeController.cs` for the template download and the uploaded file conversion.
