<h1 align="center">GroupDocs.Viewer</h1>

<h3 align="center">Render 190+ document, spreadsheet, presentation, CAD, email and image formats to HTML, PNG, JPG and PDF</h3>

<p align="center">
  <strong>GroupDocs.Viewer</strong> is an on-premise document rendering API that turns PDF, Word, Excel, PowerPoint, Visio, OpenDocument, CAD drawings, emails, archives and images into HTML pages, images or PDF, so your application can show any document in a browser without the program that made it. Render all pages or only the ones you need, read the page count and sizes before rendering, and tune the output per format: spreadsheet pagination, CAD layers and layouts, email fields, fonts and watermarks.
</p>

[![Product Page](https://img.shields.io/badge/Product%20Page-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.com/viewer/)
[![Docs](https://img.shields.io/badge/Docs-2865E0?style=for-the-badge&logo=Hugo&logoColor=white)](https://docs.groupdocs.com/viewer/)
[![Demos](https://img.shields.io/badge/Demos-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.app/viewer/family)
[![API](https://img.shields.io/badge/API-2865E0?style=for-the-badge&logo=html5&logoColor=white)](https://reference.groupdocs.com/viewer/)
[![Blog](https://img.shields.io/badge/Blog-2865E0?style=for-the-badge&logo=WordPress&logoColor=white)](https://blog.groupdocs.com/category/viewer/)
[![Search](https://img.shields.io/badge/Search-2865E0?style=for-the-badge&logo=searchengin&logoColor=white)](https://search.groupdocs.com/)
[![Support](https://img.shields.io/badge/Support-2865E0?style=for-the-badge&logo=Discourse&logoColor=white)](https://forum.groupdocs.com/c/viewer)
[![Temp License](https://img.shields.io/badge/Temp%20License-2865E0?style=for-the-badge&logo=rocket&logoColor=white)](https://purchase.groupdocs.com/temporary-license)

## Latest Viewer News & Updates
* **NEW:** Released [GroupDocs.Viewer for Python via .NET 26.11](https://releases.groupdocs.com/viewer/python-net/release-notes/) on [PyPI](https://pypi.org/project/groupdocs-viewer-net/), on the 26.10 engine and .NET 10: a `groupdocs-viewer` command opens a document or a folder in the browser, a running render can be cancelled, pages render to memory through Python functions, and a licence that cannot be applied raises `LicenseError`.
* Released [GroupDocs.Viewer.Mcp 26.9](https://www.nuget.org/packages/GroupDocs.Viewer.Mcp), an MCP server that lets AI agents (Claude, Cursor, GitHub Copilot) render and inspect documents **locally**: files never leave your machine. [Get started](https://products.groupdocs.com/viewer/mcp/).
* Published [GroupDocs.Viewer 26.10](https://www.nuget.org/packages/GroupDocs.Viewer/) for .NET on NuGet: builds for .NET 8 and .NET 10, CAD layers that can be shown and hidden in HTML output without rendering again, and patched cryptography packages.
* Published GroupDocs.Viewer 26.9 for [Java](https://releases.groupdocs.com/java/repo/com/groupdocs/groupdocs-viewer/26.9/) and for [Node.js via Java](https://www.npmjs.com/package/@groupdocs/groupdocs.viewer): OFD documents, PDF annotations that are hidden by default, page numbering for Word documents, and their resolution when rendered to images.

## Supported Platforms & Repository Groups

### .NET Document Viewer (C#, ASP.NET, Services)
High-performance on-premise rendering of 190+ formats to HTML, images and PDF. `dotnet add package GroupDocs.Viewer`
* **[GroupDocs.Viewer-for-.NET](https://github.com/groupdocs-viewer/GroupDocs.Viewer-for-.NET)**: Core API examples, plugins and showcase projects.
* **[GroupDocs.Viewer-for-.NET-UI](https://github.com/groupdocs-viewer/GroupDocs.Viewer-for-.NET-UI)**: A document viewer UI for ASP.NET Core applications.

```csharp
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;

// Load the source PDF file
using (var viewer = new Viewer("resume.pdf"))
{
    // Set output HTML options, one file per page
    var viewOptions = HtmlViewOptions.ForEmbeddedResources("page{0}.html");

    // Render PDF to HTML with embedded resources
    viewer.View(viewOptions);
}
```

### Java Document Viewer (Maven, Spring Boot)
Native Java library with the same rendering, from the [GroupDocs Maven repository](https://releases.groupdocs.com/java/repo/): `com.groupdocs:groupdocs-viewer:26.9`.
* **[GroupDocs.Viewer-for-Java](https://github.com/groupdocs-viewer/GroupDocs.Viewer-for-Java)**: Runnable Java examples and demo projects.
* **[GroupDocs.Viewer-for-Java-UI](https://github.com/groupdocs-viewer/GroupDocs.Viewer-for-Java-UI)**: A document viewer UI for Java web applications.
* **[Render EML with attachments](https://github.com/groupdocs-viewer/groupdocs-viewer-java-render-eml-with-attachments)**, **[render ZIP archives](https://github.com/groupdocs-viewer/groupdocs-viewer-java-render-zip-archives)** and **[view password-protected documents](https://github.com/groupdocs-viewer/groupdocs-viewer-java-view-password-protected-documents)**: Use-case showcases.

```java
import com.groupdocs.viewer.Viewer;
import com.groupdocs.viewer.options.HtmlViewOptions;

// Instantiate Viewer
try (Viewer viewer = new Viewer("resume.pdf")) {
    // Set output HTML options, one file per page
    HtmlViewOptions viewOptions = HtmlViewOptions.forEmbeddedResources();

    // Render PDF to HTML with embedded resources
    viewer.view(viewOptions);
}
```

### Node.js Document Viewer (Node.js via Java)
The Java engine from Node.js. `npm install @groupdocs/groupdocs.viewer`
* **[GroupDocs.Viewer-for-Node.js-via-Java](https://github.com/groupdocs-viewer/GroupDocs.Viewer-for-Node.js-via-Java)**: Runnable Node.js examples.

```javascript
const groupdocs = require('@groupdocs/groupdocs.viewer');

// Instantiate Viewer
const viewer = new groupdocs.Viewer("resume.pdf");

// Set output HTML options, one file per page
const viewOptions = groupdocs.HtmlViewOptions.forEmbeddedResources();

// Render PDF to HTML with embedded resources
viewer.view(viewOptions);
viewer.close();
```

### Python Document Viewer (Python via .NET)
The .NET engine from Python 3.5 to 3.14, on Windows, Linux and macOS, with the runtime embedded. `pip install groupdocs-viewer-net`
* **[GroupDocs.Viewer-for-Python-via-.NET](https://github.com/groupdocs-viewer/GroupDocs.Viewer-for-Python-via-.NET)**: Runnable Python examples for every documented scenario.
* **[GroupDocs.Viewer-for-Python-via-.NET-UI](https://github.com/groupdocs-viewer/GroupDocs.Viewer-for-Python-via-.NET-UI)**: A document viewer UI to mount into FastAPI, Flask or Django, or to run on its own.
* [PyPI](https://pypi.org/project/groupdocs-viewer-net/) · [Docs](https://docs.groupdocs.com/viewer/python-net/) · [API reference](https://reference.groupdocs.com/viewer/python-net/) · [Releases](https://releases.groupdocs.com/viewer/python-net/)

```python
from groupdocs.viewer import Viewer
from groupdocs.viewer.options import HtmlViewOptions

def render_pdf_to_html():
    # Instantiate Viewer
    with Viewer("resume.pdf") as viewer:

        # Set output HTML options, one file per page
        view_options = HtmlViewOptions.for_embedded_resources("page_{0}.html")

        # Render PDF to HTML with embedded resources
        viewer.view(view_options)

if __name__ == "__main__":
    render_pdf_to_html()
```

Or open a document, or a whole folder, in your browser: `groupdocs-viewer resume.pdf` ([how it works](https://docs.groupdocs.com/viewer/python-net/view-documents-in-the-browser/)).

### MCP Server for AI Agents (Claude, Cursor, Copilot)
Let AI agents render and inspect documents through the GroupDocs engine, **locally over MCP**: no uploads, no cloud; it runs in evaluation mode out of the box and with your existing license.
* **[GroupDocs.Viewer.Mcp](https://github.com/groupdocs-viewer/GroupDocs.Viewer.Mcp)**: The MCP server, with one-click IDE install buttons, a NuGet tool and a Docker image.
* **[GroupDocs.Mcp.Installer](https://github.com/groupdocs/GroupDocs.Mcp.Installer)**: Cross-platform installer, per-client registration and post-install verification.
* **[GroupDocs.Viewer.Mcp.Tests](https://github.com/groupdocs-viewer/GroupDocs.Viewer.Mcp.Tests)**: Integration suite that verifies every published release.

```bash
# Install and run in one command (.NET 10), then just ask your agent:
dnx GroupDocs.Viewer.Mcp --yes
```

> "Render page 1 of report.pdf and show me the image."
> "How many pages does contract.docx have, and what size is each page?"

🌐 [Product page](https://products.groupdocs.com/viewer/mcp/) · 📘 [MCP documentation](https://docs.groupdocs.com/viewer/mcp/) · 📦 [NuGet](https://www.nuget.org/packages/GroupDocs.Viewer.Mcp) · [All GroupDocs MCP servers](https://docs.groupdocs.com/total/mcp/servers/)

### Business Use-Cases
* **Document portals:** Show uploaded files in the browser, whatever program made them.
* **Previews and thumbnails:** Page images for search results, file managers and content management systems.
* **Secure viewing:** Hand out HTML or images instead of the source file, with a text watermark on every page.
* **Email and archives:** Read MSG and EML messages with their attachments, and the files inside ZIP archives.
* **Engineering:** Review DWG and DXF drawings with their layouts and layers, without a CAD program.

---

## ✅ API Key Features & Benefits
* **190+ formats**: PDF, DOCX, DOC, RTF, ODT, XLSX, XLS, CSV, ODS, PPTX, PPT, ODP, VSDX, DWG, DXF, MSG, EML, ZIP, PNG, JPEG, TIFF, SVG and more.
* **Four outputs**: HTML with embedded or external resources, PNG, JPEG and PDF.
* **Only what you need**: Render chosen pages, and read the page count, page sizes and attachments first.
* **Spreadsheets**: One page per sheet, sheets split into pages, print areas and page breaks.
* **CAD**: Render by width, height or scale, choose layouts, and show or hide layers.
* **Fonts and watermarks**: Your own font folders, a default font, and text watermarks.
* **Password-protected documents**: Open them with their password.

## 🆘 Technical Support & Resources
* **Documentation:** Full guides and tutorials at [docs.groupdocs.com/viewer](https://docs.groupdocs.com/viewer/).
* **Support:** Expert help at the [GroupDocs Free Support Forum](https://forum.groupdocs.com/c/viewer).
* **Evaluation:** Get a [Temporary License](https://purchase.groupdocs.com/temporary-license) for full feature testing.
* **Live Demo:** Try rendering online at [GroupDocs.Viewer apps](https://products.groupdocs.app/viewer/family).

## 🏷️ Tags

`python` `mcp` `mcp-server` `ai-agents` `document-viewer` `document-rendering` `html5-viewer` `pdf-to-html` `docx-to-html` `excel-viewer` `pptx-viewer` `cad-viewer` `email-viewer` `on-premise` `dotnet` `java` `nodejs`
