# aspnetcore-doc-to-pdf-esignature-workflow

An ASP.NET Core proof of concept that uses Syncfusion DocIO and PDF libraries to evaluate Word-to-PDF conversion and electronic signature workflows, including PDF-first and Word-first signing approaches.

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

## Testing

No automated tests exist yet. To check the sample by hand:

1. Start the application with `dotnet run` from `ASP-NET-Core-PDF-Viewer/`.
2. Open the home page and confirm the PDF Viewer loads the converted template.
3. Choose **Open DOCX** and select a `.docx` or `.doc` file. Confirm the spinner appears, then the converted PDF displays.
4. Upload a file with any other extension. Confirm the server returns a "Please select a .docx or .doc file." message.
5. Confirm the signature annotation appears on page 1 of the displayed document.

## Notes for reviewers

- The Syncfusion PDF Viewer resource URL in `Index.cshtml` points to the Syncfusion CDN. The page needs internet access to render the viewer.
- The `PathBase` setting and the hard-coded `UsePathBase` call in `Program.cs` both affect URLs. Check both when you change hosting.
- The signature annotation uses a fixed drawn path and position. It is a demo placeholder, not a signature-capture workflow.
- A Syncfusion license key is required for production use. This repository does not include one.
